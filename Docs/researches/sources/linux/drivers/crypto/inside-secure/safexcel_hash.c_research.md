# Research: sources/linux/drivers/crypto/inside-secure/safexcel_hash.c

## Purpose
This file implements Safexcel hardware-backed hashing and MAC operations for the Linux Crypto API. It covers plain hashes, HMAC, CBC-MAC/XCBC-MAC/CMAC, SHA3 variants, state export/import, cache-aware continuation, and the descriptor generation needed to execute these operations on the Safexcel engine.

## Important APIs/data structures
- `struct safexcel_ahash_ctx` stores transform-level state: hardware context base, selected digest algorithm, key size, CBC-MAC/XCBC-MAC behavior flags, and software fallback/precompute helpers for SHA3/HMAC cases.
- `struct safexcel_ahash_req` stores per-request state: queued length tracking, digest mode, state buffer, DMA mappings, partial-block caches, finish/continuation flags, endian behavior, and HMAC/XCBC special handling.
- `safexcel_hash_token()` emits the token sequence for input hashing and digest extraction.
- `safexcel_context_control()` builds hardware control words for first-block hashing, continuation hashing, HMAC finalization, zero-length HMAC handling, and XCM/CBC-MAC variants.
- `safexcel_ahash_send_req()` constructs descriptors from cached data plus request scatterlists and binds a result DMA buffer to the state array.
- `safexcel_ahash_update()`, `safexcel_ahash_final()`, `safexcel_ahash_finup()`, `safexcel_ahash_export()`, and `safexcel_ahash_import()` expose the Crypto API lifecycle.
- `safexcel_hmac_setkey()` and helpers compute ipad/opad-derived internal states using nested software ahash operations.
- Multiple `struct safexcel_alg_template` instances register SHA1/SHA2/SHA3/MD5/SM3 hashes and HMACs plus CBC-MAC/XCBC-MAC/CMAC families.

## Control flow
- Algorithm-specific init functions such as `safexcel_sha1_init()`, `safexcel_hmac_sha256_init()`, or `safexcel_sha3_256_init()` clear the request state, choose the hardware digest mode, and seed state/length fields for plain hash or HMAC operation.
- `safexcel_ahash_update()` appends request data to the driver-visible logical message length, caches sub-block fragments when necessary, and enqueues work once enough data is present or when the request is marked as the last chunk.
- `safexcel_ahash_enqueue()` allocates the hardware context record on first use, decides whether cached context invalidation is required, and pushes the request to the selected hardware ring queue.
- `safexcel_ahash_send_req()` combines cached bytes and mapped scatterlist segments into command descriptors, configures the context control words, attaches a result descriptor for the digest/state output, and updates the processed-byte counter.
- Completion handling in `safexcel_handle_req_result()` unmaps DMA, copies final digest bytes to the caller when appropriate, and may launch a second pass for HMAC finalization when the hardware path produced only the inner digest.
- `safexcel_ahash_final()` also short-circuits several zero-length cases in software: standard zero-message digests, CRC32-style zero-length XCM, zero-length CBC-MAC, zero-length XCBC/CMAC, and zero-length HMAC padding/finalization setup.
- SHA3 paths can bypass or mix with fallback implementations through `safexcel_sha3_fbcheck()` and related fallback `update/final/finup/digest` functions, reflecting incomplete or conditional hardware handling.

## Dependencies
- Linux ahash/shash interfaces and digest helpers from `<crypto/hmac.h>`, `<crypto/md5.h>`, `<crypto/sha1.h>`, `<crypto/sha2.h>`, `<crypto/sha3.h>`, and `<crypto/sm3.h>`.
- DMA mapping and buffer management infrastructure.
- Shared Safexcel core definitions from `"safexcel.h"` for ring submission, context records, result processing, invalidation, and export-state sizing.
- AES helper code for CMAC/XCBC zero-length handling and subkey processing.
- Software fallback ahash/shash instances for SHA3 and HMAC precomputation.

## Integration points
- Exposes many Crypto API ahash algorithms under standard names such as `sha1`, `hmac(sha256)`, `cmac(aes)`, and `sha3-512`.
- Uses the shared ring/worker engine through `ctx->base.send = safexcel_ahash_send` and `ctx->base.handle_result = safexcel_handle_result`.
- Shares context-cache invalidation semantics with the cipher side through `ctx->base.ctxr`, `ctx->base.needs_inv`, and `safexcel_invalidate_cache()`.
- Supplies `safexcel_hmac_setkey()` as a cross-file service used by the cipher AEAD layer to prepare HMAC state for authenc constructions.

## Risks
- Partial-block caching and `processed/len` bookkeeping are complex; mistakes can corrupt continuation hashes without obvious immediate crashes.
- HMAC finalization sometimes runs as a second queued operation, so completion ordering and invalidation behavior are subtle.
- SHA3 support mixes hardware and software fallback logic; state import/export and `fb_init_done/fb_do_setkey` handling are potential sources of divergence.
- Several zero-length special cases are manually synthesized in software, which must stay bit-exact with the expected digest/MAC definitions.
- CBC-MAC/XCBC/CMAC padding logic is easy to regress because it conditionally borrows bytes, pads blocks, and XORs subkeys before hardware submission.

## Test/build signals
- Build-time support is signaled by many `struct safexcel_alg_template` registrations with standard Crypto API names and `cra_driver_name` values.
- Runtime diagnostics include warnings for oversized hash counters, invalidation errors, result-descriptor retrieval failures, and DMA mapping failures.
- Export/import support is explicitly implemented, which is a good signal that incremental hashing and state checkpointing are intended use cases.
- No dedicated tests appear in this file; practical validation signals are successful digest/HMAC registration, correct zero-length outputs, and stable continuation behavior across update/final/import/export sequences.
