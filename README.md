# parkview-gateway

> Formerly `api-gateway`.

Single entry point of the Park & View platform (Spring Cloud Gateway, WebFlux, Java 24).
Browsers, drivers and cameras talk only to this service; everything behind it is internal.

```
Browser / camera --HTTPS--> api-gateway --> session | rule | mapping | payment | notification | lookup | file | auth | ingestion | ai | event-streaming
                              |
                              +-- validates the Keycloak JWT (ES256, JWKS, issuer + audience)
                              +-- CORS (answered before authorisation), request id, rate limits, size limits, timeouts
                              +-- strips identity headers a client could spoof, adds the ai-detection key on the AI route
```

The services validate the JWT again and enforce object ownership (an operator's sites and a driver's plates are looked up by the services at authentication-service, not carried in the token; the gateway never asks, it enforces role and permission only); the gateway keeps
unauthorised traffic away from them and gives every error the same shape.

## Structure

Code layout (`com.parkview.gateway`):

* `config`: `SecurityConfig` (chain: CORS, headers, actuator rules; the 401/403 writers and the key check of `/actuator/prometheus` are injected), `JwtDecoderConfig` (ES256/JWKS decoder with issuer and audience), `CorsConfig`, `RedisConfig` (the rate-limit key), `DocsRoutesConfig` (docs routes and Swagger UI entries, both generated from `parkview.gateway.services`) and the `@ConfigurationProperties` records.
* `security`: `RuleAuthorizer` (applies `parkview.gateway.rules`), `InternalKeyAuthorization` (the internal key of `/actuator/prometheus`), `AudienceValidator`, `ParkviewJwtConverter` (claims to authorities, parsed with `Role` and `PermissionClaims` of parkview-security-core), `Permissions` (catalogue), `SseTokenPaths` + `SseTokenBearerConverter` (`?token=` on SSE paths), `RoleHeader` (value of `X-User-Role`).
* `filter`: global route filters (`SseTokenForwardFilter` -2, `AuthForwardFilter` -1, `AccessLogFilter`).
* `web`: edge headers (`EdgeHeadersWebFilter`, `PlatformHeaders`: the platform-only header names, set and stripped from the same constants), error handler, `ProblemWriter` (problem+json writer bean), `GatewayProblem` (keys and English texts of one error), `ProblemAuthenticationHandlers` (401 and 403 of the chain).

`application.yml` defines every downstream URL once, under `parkview.gateway.services` (name, `url`, `docs`); a route's `uri` is `${parkview.gateway.services.<name>.url}`. The rate-limit tiers, the request size limits and the retry policy are written once in the `route-templates` block at the top of the file and used with YAML aliases (`- *rate-standard`); SnakeYAML allows 50 aliases per file (30 are used), so a route with a value of its own spells it out. Spring Cloud Gateway keeps one Redis bucket per route and client key, so a tier is a limit per route.

## Routing table

| Path prefix | Service | Notes |
|---|---|---|
| `/api/v1/auth/locales` | identity-service | the language list, public (`GET`/`HEAD`); nothing else under `/api/v1/auth` is routed: signing in, signing up, refreshing and signing out are Keycloak's (the browser talks to it directly, ADR 0022 D4, ADR 0023 D5), so the former `login`, `register`, `refresh`, `reset-password`, `oauth/**`, `logout` and `me` have neither a route nor a rule |
| `/api/v1/access/**` | authentication-service | roles, grants and audit log (ADR 0002); `access:read` for reads, `role:manage` to create, change or delete a role (`/access/roles/**`), `access:manage` for everything else that writes (roles and sites of a user, and `POST /access/users/invite` to invite a new operator), `GET /access/me/**` for any signed-in user |
| `/api/v1/users/**` | authentication-service | plates and profile of the signed-in user (`GET`/`POST users/me/plates`, `DELETE users/me/plates/*`, `GET`/`PUT users/me/profile`; any role, the service uses the token subject) |
| `/api/v1/violations/**`, `/api/v1/permits/**`, `/api/v1/fines/**`, `/api/v1/disputes/**` | rule-service | fines: any signed-in user, the service decides on ownership and sites; `GET fines` (the list across the caller's sites), `GET fines/site-summaries` (unpaid fines of all sites of the caller) and `GET fines/*/evidence` `violation:read`; disputes: `POST fines/*/dispute`, `GET fines/*/dispute`, `GET fines/*/explanation` and `POST disputes/*/withdraw` any signed-in user (the service decides on ownership), reads of the review queue and of a dispute (`GET`/`HEAD` `/disputes`, `/disputes/**`) `fine:read`, the decision and every other change (`POST disputes/*/decision`) `fine:manage`; permits: `GET`/`HEAD` `permit:read`, grant and revoke `permit:manage` |
| `/api/v1/sessions/**` | session-service | `count/active` public, the rest see the rules below |
| `/api/v1/mapping/**`, `/api/v1/zones/**`, `/api/v1/sites/**` | parking-mapping-service | spot writes: `spot:write`, zone and site writes: `zone:write`, management reads of sites and zones (`GET`/`HEAD` `mapping/sites`, `mapping/sites/*`, `mapping/zones`, `mapping/zones/*`; ADR 0017): `zone:read`, map history (`zones/*/versions`, `zones/*/changes`, `sites/*/versions`, `sites/*/changes`, `spots/*/changes`): `spot:read`; parking areas and camera views (`GET mapping/areas/**`, `GET mapping/sites/*/areas`, `GET mapping/views/**`, `GET mapping/cameras/*/views`): `spot:read`, their writes (every non-GET method under `mapping/**`) `spot:write`; rules of a zone or a site: writes (`POST`/`PUT`/`PATCH`/`DELETE` on `zones/*/rules/**`, `mapping/sites/*/rules/**`, `sites/*/rules/**`) `zone:write`, reads (`GET zones/*/rules`, `GET sites/*/rules`) any signed-in user (the rules are the information on the parking sign); the history of the rules (`GET mapping/sites/*/rule-changes`, `GET sites/*/rule-changes`: who changed which rule, before and after) `zone:read`; site spots, areas, imports and rollback under `sites/*` `spot:write` like their zone twins (ADR 0009) |
| `/api/v1/events/**` | event-streaming | SSE, no response timeout, `?token=` allowed on `/stream/**` only |
| `/api/v1/cameras/**` | ingestion-service | rewritten to `/cameras/**` (the bare `/api/v1/cameras` list becomes `/cameras`); `ingest`, `heartbeat`, `observations` and `picture` are public (camera api key; `ingest` and `capture` have their own route with a 35 s response timeout), `GET /cameras` any signed-in user (the service wants `camera:read` or `stream:operator` + site scope), `GET cameras/admin/**` (the signed URL of a stored image) `camera:read`, every other method under `cameras/admin/**` (`rotate-key`) `camera:admin`, `POST cameras/*/capture` `ai:use`, `POST cameras/*/calibration/scan` `camera:admin` at the edge (the service wants `camera:admin` **and** `ai:use`) with its own route, `GET cameras/*/ptz/presets` `camera:admin`, `POST cameras` and `PATCH`/`DELETE cameras/*` (add, change, retire) `camera:admin`, 12 MB bodies (64 KB on the scan) |
| `/api/v1/detections/**` | ingestion-service | rewritten to `/detections/**` (bare path too), 64 KB bodies, 10 req/s per IP; `GET` `violation:read`, `PATCH detections/*/review` `violation:resolve` |
| `/api/v1/files/**` | file-service | 22 MB bodies; uploads `file:upload`, `GET snapshots/**` `file:view`, `GET evidence/*/url` any signed-in user (owners need it, the service wants `file:view` of staff) |
| `/api/v1/notifications/**`, `/api/v1/lookup/**`, `/api/v1/payments/**` | notification / lookup / payment | `payments/webhook` is public (Stripe signature); `POST payments/fines/*/checkout`, `POST payments/sessions/*/checkout`, `POST payments/checkout` (several fines and parkings in one checkout), `POST payments/*/receipt` (mail a PDF confirmation of one's own completed payment), `GET payments/history`, `GET payments/methods` (which payment methods a checkout offers), `GET/DELETE payments/cards/me`, `POST payments/cards/me/setup` and `PUT payments/cards/me/autopay` (the caller's own saved card and autopay of parking) and `GET payments/review` (admin only in the service) need a valid token, every other path under `payments` is denied; everything under `notifications/**` (list, read, read-all, push-subscription, test-push) needs a valid token, the service scopes it to the token subject |

GET requests to read-only services are retried twice on 502/503/504. Upstream calls time out after 15 s
(connect 2 s), except the stream of `/api/v1/events/**` (no timeout), `POST /api/v1/cameras/ingest` and `POST /api/v1/cameras/*/capture`
(route `ingestion-anpr`, never retried, 35 s: ingestion waits up to 30 s for the plate reading of detection, which takes about 25 s at most,
so each limit is shorter than the one around it) and `POST /api/v1/cameras/*/calibration/scan`, which has
its own route (`ingestion-calibration-scan`, declared before `ingestion-service`, never retried) with a response timeout of
60 s: the scan moves a PTZ camera, takes a picture and has it analysed, which takes seconds. The longer timeout is route
metadata (`response-timeout`, in milliseconds), so it applies to that path only. Failures are returned as `application/problem+json` without internal details.

## Authorisation rules

Declared in `application.yml` under `parkview.gateway.rules` (first match wins, **default: denied**; "any valid token" is an explicit `AUTHENTICATED` rule):

| Access | Meaning |
|---|---|
| `PUBLIC` | no token needed |
| `AUTHENTICATED` | any valid token |
| `PERMISSION` | the token holds the authority named in the rule's `permission` field (e.g. `permission: "zone:write"`); `permission:` alone implies `access: PERMISSION`, which can still be written out |
| `OPERATOR` | `app_metadata.role` = operator or admin (kept for rules that really mean "a role"; no shipped rule uses it) |
| `ADMIN` | `app_metadata.role` = admin |

A rule can also give the permission of the reads and of the writes of the same paths: `{ paths: ["/api/v1/permits", "/api/v1/permits/**"], read: "permit:read", write: "permit:manage" }`. `read` covers `GET` and `HEAD`, `write` covers `POST`, `PUT`, `PATCH` and `DELETE`; the two sets never overlap, so a pair does not depend on the order of the rules (the old "every other method" rule after a `GET, HEAD` rule is gone). A rule with `read` or `write` alone leaves the other methods to the rules below, and in the end to the deny. `read`/`write` cannot be combined with `methods`, `permission` or an access other than `PERMISSION`. Other methods (`TRACE`, non-standard ones) match no read/write rule and are denied.

The operator and admin functions are guarded by permissions, one per function; reads and writes are apart where the GUI needs it (`fine:read` / `fine:manage`, `camera:read` / `camera:admin`, `permit:read` / `permit:manage`; a write permission does not imply its read permission) (`/ai/**` `ai:use`, `GET`/`HEAD` `/cameras/admin/**` `camera:read` and the other methods `camera:admin`,
`/lookup/**` `lookup:vehicle`, `GET`/`HEAD` `/permits/**` `permit:read` and the other methods `permit:manage`, `sessions/zone/**`, `sessions/site/**` and `GET sessions/site-summaries` (the counts of all sites of the caller) `session:read`, session start and pay `session:manage`,
`GET sessions/search` and `GET sessions/*/history` `session:read`, `POST sessions/*/end`, `POST sessions/*/void` and `PATCH sessions/*` (one segment, so not `.../pay`) `session:correct`,
`POST fines/*/void` and `POST fines/*/mark-paid` `fine:manage`, `GET fines/*/history`, `GET fines/*/evidence` (frozen evidence incl. camera snapshots), `GET fines` and `GET fines/site-summaries` `violation:read`,
`GET`/`HEAD` `/disputes` and `/disputes/**` (review queue, one dispute, its history) `fine:read` and every other method (decision) `fine:manage` (listed after `POST disputes/*/withdraw`, which any signed-in user may call: rule-service checks that the dispute is the caller's),
`violations/zone/**` and `violations/site/**` `violation:read`, `violations/*/resolve` `violation:resolve`, `events/status` and `events/stream/operator`
`stream:operator`, mapping writes `spot:write`, zone writes `zone:write`, management reads of sites and zones `zone:read`, map history GETs `spot:read`, evidence and snapshot uploads `file:upload`, snapshot GETs `file:view`,
`POST cameras/*/capture` `ai:use` (listed after `cameras/admin/**`, so a camera id `admin` stays under the admin rules), `POST cameras/*/calibration/scan` and `GET cameras/*/ptz/presets` `camera:admin` (a rule names one permission, so the scan, which ingestion-service restricts to `camera:admin` **and** `ai:use`, is checked for `camera:admin` here and for both there), `POST cameras` and `PATCH`/`DELETE cameras/*` `camera:admin` (add, change and retire a camera), `GET mapping/areas/**`, `GET mapping/views/**` and `GET mapping/cameras/*/views` `spot:read` (staff read parking areas and camera views with their pictures; drivers do not; the writes are the `spot:write` rule for `mapping/**`), `GET detections` and `GET detections/**` `violation:read`, `PATCH detections/*/review` `violation:resolve`,
`/access/**` `access:read` for GET, `role:manage` for POST/PUT/PATCH/DELETE on `/access/roles/**` and `access:manage` for the rest, including `POST /access/users/invite`). Deliberately **not** gated by a permission here, because one gateway permission cannot express them or the service decides on ownership and sites; each is an explicit
`AUTHENTICATED` rule (any valid token): `GET /files/evidence/*/url` (owner of the fine, or staff with `file:view`), `POST /zones/check-overlap` (service accepts `zone:read`, `spot:read`, `zone:write` or `spot:write`,
ahead of the zone-write rule), the public catalogue every signed-in user reads (ADR 0017; `GET` and `HEAD` of `mapping/zones/*/spots`, `mapping/zones/*/geojson`, `mapping/spots/*`, `mapping/sites/*/spots[/geojson]`, `zones`, `zones/nearest`, `zones/*/rules`, `sites`, `sites/*`, `sites/*/spots[/geojson]`, `sites/*/rules`; the rules need no permission and no site scope, parking rules are what the sign says),
the other endpoints of rule-service under `/fines` (`GET fines/plate/*`, `fines/site/*`, `fines/zone/*`, `fines/*`, plus `GET fines/*/explanation` and `GET`/`POST fines/*/dispute`, which drivers use for their own fines; rule-service answers 404 for fines the caller may not see), `users/me/plates` and `users/me/profile` (the methods the service serves),
`GET /cameras` and `GET cameras/*` (the list and the status of a camera, the service wants `camera:read` or `stream:operator`), `GET sessions/plate/*` and `GET sessions/*` (one session), `GET sessions/*/events`, `GET violations/plate/*` (a driver's own plates or `violation:read`),
the `payments` calls above and the notification calls (`GET notifications`, `PATCH notifications/*/read`, `POST notifications/read-all` and `test-push`, `PUT`/`DELETE notifications/push-subscription`). `GET` endpoints also allow `HEAD`. There is no prefix rule for all methods (`/fines/**`, `/users/**`, `/notifications/**`, `/auth/**` used to be): every endpoint of those services is listed, so a path or method a service does not serve is denied at the edge (the sign-in endpoints of `/auth` are `PUBLIC`: `GET` and `HEAD` `locales` and `me`, `POST` `login`, `register`, `refresh`, `reset-password`, `oauth/authorize`, `oauth/token`, `logout`; `me` and `logout` check the token in the service). A new endpoint of those services needs its line in `application.yml`.

**Deny by default.** `SecurityConfig` ends with `denyAll()`: a request no rule matches is refused whether a route exists for it or not (401 without a token, `application/problem+json` 403 with one), so an endpoint a service adds is
unreachable through the gateway until a rule lists it (the same goes for a method a rule does not list, e.g. `GET sessions/*/end`). `/internal/**` has neither a route nor a rule and must never get one; `/actuator/**` is denied
except health, info and the key-protected `prometheus`.
`permission`, `read` and `write` must name a permission in the catalogue (`Permissions`, mirrors
`parkview-e2e/contracts/permissions.json`): a misspelt or unknown name **fails the startup** instead of guarding nothing.

Claims (issued by Keycloak: a mapper over the user attribute `role`; `permissions` only in the stack where `parkview.permissions.source=claim`, ADR 0022 D3):

* `app_metadata.role` (`admin` \| `operator` \| `driver`) becomes `ROLE_*`; ADMIN implies OPERATOR.
* The permissions of the caller come from the claim `app_metadata.permissions` (the default, `parkview.permissions.source=claim`) or from identity-service (`directory`, ADR 0022 D3,
  see "Permissions from a directory" below). In both cases each permission becomes one authority, named exactly like the permission. Names are matched exactly (no prefix, case folding or wildcards); an entry that is not of the form `resource:action` (e.g. `ROLE_ADMIN`) is dropped, never granted.
* Nothing else is read: the token carries no `sites` and no `plates` claim (ADR 0011), so the gateway has no site or plate scope and makes no site or plate lookup of its own.
* A token **without** the `permissions` claim has no permissions, whatever its `role` (a `role=admin` token without the claim must not hold everything); there is no fallback or switch. The role authority still comes from `role`. A token whose claim is `[]` has none either: an admin whose permissions were all revoked holds nothing.

## Security behaviour worth knowing

* Tokens are verified with ES256 against the JWKS of the configured issuer (`PARKVIEW_SECURITY_JWKS_URI`, default `<issuer>/.well-known/jwks.json`); issuer and `aud=parkview-api` (`PARKVIEW_SECURITY_AUDIENCE`) are checked.
* `X-User-Id`, `X-User-Role`, `X-User-Email`, `X-Internal-Api-Key` sent by a client are removed. `X-User-Id`/`X-User-Role` are then set from the verified JWT as a convenience for the services (they must not use them for authorisation).
* CORS is part of the security chain, so preflight requests work without a token. Allowed origins: `FRONTEND_URL` (comma separated). No credentials/cookies.
* `?token=` is honoured only on `parkview.gateway.sse-token-paths`; it is moved into the `Authorization` header and removed from the URL before proxying.
* The rate-limit key of an anonymous call (the public fine page, camera ingest) is the client address resolved with Spring Cloud Gateway's `XForwardedRemoteAddressResolver.maxTrustedIndex(GATEWAY_TRUSTED_PROXIES)` (`0`: the socket address, `X-Forwarded-For` ignored), never the first `X-Forwarded-For` entry a client may have written itself; `server.request.header.forwarded.strategy` (Boot 4 name of `server.forward-headers-strategy`) is not set because it would take that first entry as the remote address. An authenticated call is keyed by the user. The literal bucket `unknown` is used only when no address can be resolved.
* The access log records route id, status, duration and user id - never paths or query strings (they carry plates and tokens).
* `/actuator/health` and `/actuator/info` are public; `/actuator/prometheus` requires the internal API key; everything else is denied.

## Error texts and languages

The errors the gateway writes itself (401 and 403 of the security chain, no route, upstream down or too slow, unexpected failure) are
`application/problem+json` whose `title` and `detail` (and `message`, its copy) are in the language of the caller: the
`Accept-Language` header decides (`sv`, `sv-SE`, `en`...), a missing or unknown language gets English, never the language of the
server. Each carries the stable `code` of its detail (`error.unauthorized`, `error.forbidden`, `error.noRoute`,
`error.upstreamUnavailable`, `error.upstreamTimeout`, `error.internal`, `error.http.<status>`), which clients may switch on; the code
never changes, the text may. Errors of the services behind the gateway pass through untouched (the services translate them, with the same
header). Logs stay English. The reactive chain has no MVC locale resolver: `RequestLocales` reads the header of the exchange.

* The texts live in `src/main/resources/messages/errors.properties` (English base, complete) and `errors_sv.properties` (Swedish):
  `title.<reason>` and `error.<reason>`; a status without an entry (for example 418) keeps the English reason phrase.
  `ErrorBundleParityTest` checks keys, placeholders and apostrophes of a new language file.
* In code: `ProblemWriter.write(exchange, status, GatewayProblem)` (a bean; the problem holds the title and detail keys and the English texts that
  stay when a bundle has no entry, byte for byte the old ones). `GatewayErrorHandler` maps a failure to a status with a list of classifiers and a status to a
  `GatewayProblem` with a table; `ProblemAuthenticationHandlers` gives the chain its 401 and 403.
* The rate limiter's 429 (`RequestRateLimiter`) is Spring Cloud Gateway's own empty response and has no body to translate.
* Left English on purpose: the `IllegalArgumentException` of a rule that does not validate (start-up only) and the log lines.

## Configuration

| Variable | Default | Description |
|---|---|---|
| `PORT` | 8080 | listen port |
| `PARKVIEW_SECURITY_ISSUER` | - (required) | Expected JWT `iss`, set explicitly |
| `PARKVIEW_SECURITY_JWKS_URI` | `<issuer>/.well-known/jwks.json` | Where the signing keys are fetched |
| `PARKVIEW_SECURITY_AUDIENCE` | `parkview-api` | required `aud` claim |
| `PARKVIEW_PERMISSIONS_SOURCE` | `claim` | where the permissions of the caller come from: `claim` (the token) or `directory` (identity-service, cached in Redis; ADR 0022 D3) |
| `AUTH_INTERNAL_API_KEY` | empty | the key identity-service expects, needed with `directory` (no key: every lookup fails and every request that needs a permission is a 503) |
| `PARKVIEW_PERMISSIONS_CACHE_TTL`, `PARKVIEW_PERMISSIONS_STALE_LIMIT` | `30s`, `5m` | how long an answer is served without asking, and how long it is kept for an identity-service that does not answer |
| `OPS_API_KEY` | empty | the operations key, sent as `X-Internal-Api-Key` by the scraper to this gateway's own `/actuator/prometheus`; empty disables it (the gateway has no `INTERNAL_API_KEY`: no service calls it internally) |
| `GATEWAY_TRUSTED_PROXIES` | - (required) | `parkview.gateway.trusted-proxies`, an integer >= 0: the number of reverse proxies / load balancers between the internet and the gateway. `0` = none: `X-Forwarded-For` is ignored and the rate-limit key is the socket address. `n >= 1`: the address `n` hops from the right of `X-Forwarded-For` is the client. **Warning:** behind a load balancer set it to the number of proxies, otherwise all clients share one bucket (`0`) or a client can pick its own bucket and bypass the login limit (too high). The gateway does not start without it |
| `FRONTEND_URL` | `http://localhost:5173` | CORS origin(s) |
| `REDIS_HOST` / `REDIS_PORT` | `localhost` / `6379` | rate limiter (fails open when Redis is down) |
| `*_SERVICE_URL` etc. | `http://localhost:<port>` | downstream base URLs (defined once in `parkview.gateway.services`, the routes refer to them): `AUTH_SERVICE_URL`, `RULE_ENGINE_URL`, `SESSION_SERVICE_URL`, `PARKING_MAPPING_URL`, `EVENT_STREAMING_URL`, `INGESTION_SERVICE_URL`, `FILE_SERVICE_URL`, `NOTIFICATION_SERVICE_URL`, `LOOKUP_SERVICE_URL`, `PAYMENT_SERVICE_URL` |
| `DOCS_ENABLED` | `false` | aggregated Swagger UI at `/swagger-ui.html` (each service must have `DOCS_ENABLED=true` too); its entries and the `/docs/<service>/v3/api-docs` routes are generated from `parkview.gateway.services` (services with `docs: false`, ingestion and ai, are left out). Never in production |

## Tracing

Distributed tracing (OpenTelemetry through Micrometer Tracing, W3C `traceparent`) is **off by default**: while
`TRACING_ENABLED` is unset there is no tracer, no exporter, no trace header and no connection attempt, and the
service behaves exactly as before. It is switched on by environment variables alone:

| Variable | Default | Description |
|---|---|---|
| `TRACING_ENABLED` | `false` | The single switch (`management.tracing.export.enabled`) |
| `TRACING_SAMPLING` | `0.1` | Share of new traces recorded (`0` to `1`); a caller's sampled trace is always continued |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://localhost:4318` | OTLP/HTTP collector, spans go to `<endpoint>/v1/traces`; `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` takes a full URL |
| `OTEL_SERVICE_NAME` | `api-gateway` | Service name on the spans (default: `spring.application.name`) |
| `TRACING_TRUST_INCOMING` | `false` | `true` keeps the `traceparent` a caller sent (only behind a trusted tracing proxy); by default the gateway drops it and starts every trace itself |

Traced: every incoming request (a server span), and each proxied call to a downstream service (a client span whose
`traceparent` the service continues). The caller's own `traceparent`/`tracestate`/`baggage` headers are dropped at this
edge unless `TRACING_TRUST_INCOMING=true`, so nobody outside can join or force-sample the platform's traces. While tracing is on,
Reactor context propagation is enabled (the same as `spring.reactor.context-propagation=auto`) so the trace reaches
the filters and the log MDC.

Not traced: `/actuator/**` (probes and scrapes are dropped before export). Spans never carry request or response
bodies or tokens, and the raw URL (paths and queries hold plates and, on the stream, tokens) is removed before
export: only the route template, method and status are recorded. `requestId` in the log pattern is unchanged; with
tracing on Boot adds `[traceId-spanId]` to every log line.

## Run, test, build

The POM uses `parkview-parent` and `parkview-security-core` of [parkview-platform](https://github.com/yasin-koyuncu/parkview-platform) (the servlet starter and parkview-web are not used: the gateway is WebFlux). The artifacts come from GitHub Packages, so Maven needs a `settings.xml` with a server `github` (token with `read:packages`, see `docs/consuming.md` of parkview-platform); the Docker build takes it as a BuildKit secret.

```bash
mvn -B -ntp verify            # needs JDK 24 and Docker (Testcontainers starts Redis)
docker build --secret id=maven_settings,src=$HOME/.m2/settings.xml -t api-gateway .
```

`AuthorizationMatrixTest` runs the real rules and converter on a mock server (no sockets, no Docker) and covers permission-only tokens, tokens without a `permissions` claim holding nothing, the explicit `AUTHENTICATED` rules and the deny-by-default cases (unlisted paths, unrouted paths, `/internal/**`).
Integration tests start the real gateway, use a MockWebServer as every downstream service and serve a JWKS
for genuine ES256 token validation. On a machine where Netty cannot open selectors (some Windows setups report
"Unable to establish loopback connection") run them in a container next to a Redis container:
`docker run --rm --network <net> -e TEST_REDIS_HOST=<redis> -v "$PWD":/src -w /src maven:3.9-eclipse-temurin-24 mvn -B -ntp test`.

## Operations

Health: `/actuator/health/liveness`, `/actuator/health/readiness`. Metrics: `/actuator/prometheus` (internal key).
Every response carries `X-Request-Id`; the same id is forwarded to the services and appears in their logs.
