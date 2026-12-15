# Changelog

## Unreleased

- Depends on `com.tenavu:tenavu-circuit-breaker-connector` from Maven Central snapshots (was `mule4-circuit-breaker` from a local tag install).
- XML prefix `tenavu-circuit-breaker`; open error `TENAVU-CIRCUIT-BREAKER:OPEN`.
- MUnit runs on Mule CE; public build needs no Anypoint or EE credential.
- Maven repos: `central-snapshots` first; `mulesoft-releases` / `mulesoft-public` with snapshots disabled (avoids CI hangs probing repository.mulesoft.org for SNAPSHOTs).
- `mule-artifact.json` declares `MULE_EE` again so Exchange publish / CloudHub deploy succeed (CE `MULE` was rejected at `exchange-pre-deploy`).

## 0.1.0

- Client endpoint (`GET /orders/{circuitKey}`) wraps a call to a simulated backend in `circuit-breaker:execute`.
- Simulated backend (`GET /backend/orders`), controlled per request by the `X-Demo-Backend-Mode` header: `ok`, `always_fail`, `business_error`, `slow`.
- `global-error-handler` maps `CIRCUIT-BREAKER:OPEN` to HTTP 503, the backend's business error to 400, and its infrastructure failures to 502.
- MUnit suite covering all 5 circuit breaker scenarios: closed circuit passes, opens on failure rate, business error never opens it, half-open recovers after `resetTimeout`, independent circuit keys never interfere.
