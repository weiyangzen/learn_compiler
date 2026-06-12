# Research: sources/linux/drivers/crypto/qce/sha.h

## Purpose
Defines context and request-state types for QCE ahash support and publishes the ahash ops table consumed by the QCE core.

## Important APIs/Data Structures
- `struct qce_sha_ctx`: transform-level authentication key buffer for HMAC/CMAC.
- `struct qce_sha_reqctx`: per-request buffering, digest state, byte counts, flags, saved original SG metadata, first/last block markers, chained SG scratch space, authkey pointer/length, and result SG.
- `to_ahash_tmpl()`: maps a `crypto_tfm` back to its enclosing `struct qce_alg_template`.
- `extern const struct qce_algo_ops ahash_ops`.

## Control Flow
- `sha.c` uses `qce_sha_reqctx` to buffer partial blocks across `update()`, preserve import/export state, and carry first/last-block semantics into the shared hardware register setup code.
- HMAC and CMAC requests borrow transform-level auth key storage from `qce_sha_ctx`.

## Dependencies
- Includes scatterwalk plus SHA1/SHA2 state headers and shared QCE headers.
- Depends on Linux ahash types and request DMA-sized context allocation conventions.

## Integration Points
- Shared between `sha.c`, `common.c`, and `core.c`.
- The request context structure is large enough to carry a two-entry SG chain so updates with buffered prefixes can prepend synthetic data before the caller’s source SG.

## Risks
- The request context is stateful across async updates; import/export and completion code must keep fields in sync or later `final()` calls will hash the wrong bytes.
- `result_sg` and `sg[2]` are structural assumptions used directly by DMA setup and completion logic.

## Test/Build Signals
- Build success depends on the request-size chosen in `qce_ahash_cra_init()` matching this struct.
- Runtime signal is correct multipart hash behavior, especially around exact-block-size updates and zero-length digests.
