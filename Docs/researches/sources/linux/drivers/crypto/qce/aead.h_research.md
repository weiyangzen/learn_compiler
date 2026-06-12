# Research: sources/linux/drivers/crypto/qce/aead.h

## Purpose
Defines QCE AEAD context and per-request structures plus the external algorithm-ops declaration used by the Qualcomm Crypto Engine AEAD implementation.

## Important APIs/Data Structures
- `struct qce_aead_ctx`: stores encryption/auth keys, RFC4309 salt, authsize, fallback requirement flag, and software fallback `crypto_aead`.
- `struct qce_aead_reqctx`: request flags, IV pointer/size, source/destination SG bookkeeping, assoc/crypt lengths, CCM nonce/result buffers, RFC4309 temporary IV, and tail-placed fallback request.
- `to_aead_tmpl()`: helper that recovers the surrounding `struct qce_alg_template` from a `crypto_aead`.
- `extern const struct qce_algo_ops aead_ops`: core registration/dispatch hook.

## Control Flow
- The AEAD C file fills `qce_aead_ctx` during setkey/setauthsize/init and populates `qce_aead_reqctx` per request before queueing into the shared QCE core.
- Request context carries enough scratch storage to build synthetic SG lists for CCM associated-data formatting and for fallback dispatch without extra allocations in the fast path.

## Dependencies
- Includes `common.h` and `core.h` for shared flag definitions and `struct qce_alg_template`.
- Relies on Linux AEAD and scatterlist types through those headers and the including C file.

## Integration Points
- Shared only with `aead.c` and QCE core/common code, but it is the type bridge between algorithm registration and hardware execution.
- `QCE_CCM4309_SALT_SIZE` and `QCE_MAX_KEY_SIZE` here shape RFC4309 key parsing and request memory layout.

## Risks
- `fallback_req` must remain the last field so request-size arithmetic in `aead.c` stays valid.
- The `need_fallback` flag lives in the transform context, so incorrect reset discipline could leak one request’s decision into the next; `aead.c` explicitly clears it on use.

## Test/Build Signals
- Build success depends on the context types matching the request-size setup in `aead.c`.
- Runtime signal is correct handling of CCM, RFC4309, and authenc variants without SG bookkeeping overruns.
