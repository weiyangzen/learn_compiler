# Research: sources/linux/drivers/crypto/allwinner/sun8i-ss/sun8i-ss-hash.c

## Purpose
Implements hash and HMAC offload for the SecuritySystem engine, covering MD5, SHA-1, SHA-224, SHA-256, and HMAC-SHA1. Like the newer CE driver, it uses hardware mainly for digest-style requests and routes incremental ahash operations through a fallback implementation.

## Important APIs/Data Structures
- `struct sun8i_ss_hash_tfm_ctx`: fallback ahash handle plus HMAC ipad/opad buffers and cached key material.
- `sun8i_ss_hmac_setkey()`: derives and pads HMAC key material, including hashing oversize keys with software SHA-1.
- `sun8i_ss_hash_need_fallback()`: enforces SS-specific limits such as `MAX_PAD_SIZE`, aligned SG offsets, and only the last SG being allowed to carry a non-64-byte multiple.
- `sun8i_ss_run_hash_task()`: flow-local register programming loop for each hash SG segment.
- `sun8i_ss_hash_run()`: engine callback that assembles source/pad/result state and optionally performs two-pass HMAC sequencing.

## Control Flow
TFM init allocates the fallback ahash, records the owning device, and acquires runtime PM. Non-digest ahash methods simply wrap the fallback request. `digest()` checks whether the request can run in hardware, selects a flow, and queues work to the crypto engine. The engine callback maps SGs and result buffers, copies any non-full trailing block into the per-flow pad buffer, optionally prepends ipad for HMAC, appends Merkle-Damgard padding with `hash_pad()`, executes the hash task, and for HMAC retries a second pass with opad plus the inner digest.

## Dependencies
Uses `sun8i-ss.h`, Crypto API ahash and shash helpers, scatterwalk, DMA mapping, runtime PM, and the core file's flow scheduling. HMAC key compression depends on a software `sha1` shash allocation.

## Integration Points
- Registered from `sun8i-ss-core.c` when hash support is built and the variant advertises the algorithm.
- Shares per-flow `pad` and `result` scratch buffers allocated by the core file.
- Reports fallback and request stats through the core debugfs interface.

## Risks
HMAC support is specialized and only exposed for SHA-1 here, despite the wider hash family. The retry-based HMAC flow has subtle DMA map/unmap sequencing and reuses shared flow scratch buffers, so concurrency assumptions matter. Oversized messages near `MAX_PAD_SIZE` are forced to software; careless changes there can cause pad-buffer overruns.

## Test/Build Signals
Guarded by `CONFIG_CRYPTO_DEV_SUN8I_SS_HASH` and further filtered by the variant tables in the core file. Useful runtime signals include successful HMAC registration, absence of SG-length/alignment fallback increments, and correct two-pass HMAC behavior. The code emits explicit errors for DMA mapping failures, invalid SG counts, and timeout conditions.
