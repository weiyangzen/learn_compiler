# Research: sources/linux/drivers/crypto/qce/sha.c

## Purpose
Implements QCE ahash support for SHA1, SHA256, HMAC-SHA1, and HMAC-SHA256. It manages buffered multipart hashing, zero-message handling, DMA setup, state import/export, and algorithm registration.

## Important APIs/Data Structures
- `struct qce_sha_saved_state`: serialized subset of request state used by import/export.
- Request lifecycle:
  - `qce_ahash_init()`, `qce_ahash_update()`, `qce_ahash_final()`, `qce_ahash_digest()`
  - `qce_ahash_export()`, `qce_ahash_import()`
  - `qce_ahash_hmac_setkey()`
- Async execution:
  - `qce_ahash_async_req_handle()`
  - `qce_ahash_done()`
- Registration:
  - `qce_ahash_register_one()`
  - `qce_ahash_register()`
  - `qce_ahash_unregister()`

## Control Flow
- `qce_ahash_init()` zeros request state, marks the first block, seeds the digest with the standard IV from the registration template, and copies algorithm flags.
- `qce_ahash_update()` accumulates data until more than one block is available, preserves a trailing partial block in `rctx->buf`, and enqueues only the block-aligned prefix.
- `qce_ahash_final()` sends the buffered tail as the last block; zero-length finalization returns a precomputed zero-message hash when available.
- `qce_ahash_digest()` is the one-shot path: initialize, mark first/last, special-case zero length, then enqueue.
- `qce_ahash_async_req_handle()` maps source/result SGs, wires DMA, and calls `qce_start()`.
- `qce_ahash_done()` terminates DMA, unmaps buffers, copies digest and byte-count state from the result dump, restores original request pointers, clears first/last-block flags, and reports completion to the shared QCE core.

## Dependencies
- Uses shared QCE register/DMA/core helpers and Linux ahash APIs.
- HMAC long-key reduction recursively allocates a QCE hash transform and runs a digest through the crypto wait API.

## Integration Points
- Registers four async ahash algorithms: SHA1, SHA256, HMAC-SHA1, and HMAC-SHA256.
- Interacts with `common.c` for first/last-block hardware programming and with `core.c` for queueing/completion.
- Uses `hash_zero` pointers in `struct qce_alg_template` to emulate zero-message results without hardware submission.

## Risks
- Multipart hashing correctness depends on the exact “hold back one full block if total is block aligned” rule in `qce_ahash_update()`; changing it would break final digest production.
- `qce_ahash_hmac_setkey()` hashes long keys via a nested crypto request, which is correct but adds recursion and allocation complexity.
- DMA result-dump parsing assumes `auth_iv` contains the digest in the expected endian/layout for all supported modes.

## Test/Build Signals
- Successful registration of all four algorithms is the build/runtime integration signal.
- Zero-length digest correctness, import/export round-trips, and HMAC long-key cases are especially important behavioral tests.
