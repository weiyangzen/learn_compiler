# Research: sources/linux/drivers/crypto/starfive/jh7110-hash.c

## Purpose
This file implements the StarFive JH7110 asynchronous hash/HMAC driver for the Linux crypto API. It exposes SHA-224, SHA-256, SHA-384, SHA-512, SM3, and their HMAC variants through `ahash` registrations backed by the JH7110 hash block and a DMA-fed crypto engine request path.

## Important APIs/Data Structures
- `starfive_hash_one_request()`: main engine callback that resets hardware, loads HMAC keys when needed, DMA-feeds the message, starts final digest generation, waits for completion, and finalizes the request.
- `starfive_hash_digest()`: only operation that actually routes work to hardware. It builds `starfive_cryp_request_ctx`, records scatterlist geometry and digest/block sizes, then calls `crypto_transfer_hash_request_to_engine()`.
- `starfive_hash_init()/update()/final()/finup()/export()/import()`: these do not use hardware directly; they redirect to a fallback `ahash` transform stored in the context.
- `starfive_hash_setkey()`: pushes the HMAC key into the fallback transform and either stores the raw key or hashes oversized keys down to the digest size via `starfive_hash_long_setkey()`.
- `starfive_hash_init_tfm()`: binds the algorithm instance to a StarFive device with `starfive_cryp_find_dev()`, allocates a fallback software/lib transform, and sizes request/state storage.
- `struct starfive_cryp_ctx`: owned by the algorithm instance; this file relies on it for `cryp`, `rctx`, `ahash_fbk`, `key`, `keylen`, `is_hmac`, and `hash_mode`.
- `struct starfive_cryp_request_ctx`: populated per request with total length, input scatterlist, digest size, block size, and hash CSR bits.
- `struct ahash_engine_alg algs_sha2_sm3[]`: static registration table for all supported hash and HMAC algorithms.

## Control Flow
`*_init_tfm()` variants select fallback algorithm names such as `sha256-lib` or `hmac-sha512-lib`, set the hardware mode enum, and remember whether the instance is HMAC. A digest request enters `starfive_hash_digest()`, which zeroes the request context, stores source scatterlists and sizes, attaches the request to the device context, and submits it to the crypto engine.

Inside `starfive_hash_one_request()`, the driver resets the hash block, polls for idle, programs the hash mode, and for HMAC requests writes the key length and key words into `SHAWKR` before waiting for `KEY_DONE`. Non-HMAC requests instead set the start/first-block bits immediately. If there is message data, the function configures the DMA slave channel, maps each scatterlist element one by one, pushes it through `starfive_hash_dma_xfer()`, and unmaps it. After all payload data is staged, `starfive_hash_start()` marks the hardware operation final, the code polls for the busy bit to clear, optionally waits for `HMAC_DONE`, reads digest words from `SHARDR`, and completes the crypto-engine request.

Incremental `update`/`final`/`finup` semantics are effectively delegated to the fallback transform rather than the hardware engine. That means the registered asynchronous algorithms advertise the full `ahash` API shape, but only whole-message `digest` requests are accelerated here.

## Dependencies
- Linux crypto engine API: `crypto_transfer_hash_request_to_engine()`, `crypto_finalize_hash_request()`, `crypto_engine_register_ahashes()`.
- Linux `ahash` internals: `crypto_alloc_ahash()`, `crypto_ahash_*()` request helpers, fallback export/import support.
- DMA engine API: `dmaengine_slave_config()`, `dmaengine_prep_slave_sg()`, `dma_map_sg()`, `dma_unmap_sg()`, completion-based callback handling.
- Scatterlist helpers: `sg_nents_for_len()`, `for_each_sg()`.
- Driver-private definitions from `jh7110-cryp.h`, especially device/context structures, register bitfields, `STARFIVE_ALG_FIFO_OFFSET`, and `starfive_cryp_find_dev()`.
- Hardware MMIO and polling helpers: `writel()`, `readl_relaxed_poll_timeout()`.

## Integration Points
- Registers ten `ahash` algorithms into the crypto subsystem, with driver names such as `sha256-starfive` and `sm3-hmac-starfive`.
- Depends on another StarFive file to provide the shared device object, engine, MMIO base, DMA channels, and algorithm-wide registration lifecycle.
- Uses software/library hash implementations as fallback transforms for incremental operations, import/export, and oversized HMAC key reduction.
- Assumes platform probe already established runtime power, clock/reset, and DMA channel availability on `struct starfive_cryp_dev`.

## Risks
- Only `digest` is hardware-backed; `init`/`update`/`final`/`finup` are pure fallback calls. Any caller expecting incremental state to stay in hardware will not get that behavior.
- `ctx->rctx` is stored in the shared transform context and then consumed by the engine callback. That coupling is safe only if request serialization is guaranteed by the crypto API/engine usage for a given tfm.
- DMA transfer code processes one SG entry at a time and mutates `sg_dma_len(sg)` with alignment, which is easy to misuse if other code assumes the original SG length is preserved.
- Timeouts on reset, key loading, digest completion, or DMA completion directly fail the request; there is no recovery path beyond returning an error.
- Oversized HMAC keys are hashed using driver-specific algorithm names like `sha256-starfive`; if those algorithms are unavailable at setkey time, HMAC setup fails.

## Test/Build Signals
- Build wiring is indirect: this file exposes `starfive_hash_register_algs()` / `starfive_hash_unregister_algs()` for another compilation unit to call.
- The file includes no self-tests or Kconfig entries of its own, so the main validation signals are successful compilation against `jh7110-cryp.h`, successful algorithm registration, and runtime exercise of digest/HMAC digest requests.
- Distinct algorithm registrations cover SHA-2, SM3, and HMAC variants, so smoke tests should verify both plain digest and HMAC digest paths, especially oversized HMAC keys and zero-length messages.
