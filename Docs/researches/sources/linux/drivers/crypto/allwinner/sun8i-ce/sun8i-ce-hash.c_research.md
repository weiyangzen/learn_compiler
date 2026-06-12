# Research: sources/linux/drivers/crypto/allwinner/sun8i-ce/sun8i-ce-hash.c

## Purpose
Implements one-shot hash offload for MD5, SHA-1, SHA-224, SHA-256, SHA-384, and SHA-512 on sun8i-ce hardware. The file is deliberately conservative: incremental `init/update/final` style operations are routed to a fallback ahash implementation, while direct `digest` requests may go to hardware if the scatterlist layout is acceptable.

## Important APIs/Data Structures
- `struct sun8i_ce_hash_tfm_ctx`: stores the device pointer and fallback ahash TFM.
- `struct sun8i_ce_hash_reqctx`: request-local flow selection, DMA addresses, padded tail buffer, and fallback request.
- `sun8i_ce_hash_need_fallback()`: enforces hardware constraints such as nonzero length, aligned SG offsets, word-sized chunks, and `MAX_SG - 1` limit for reserving one padding SG.
- `sun8i_ce_hash_prepare()` / `sun8i_ce_hash_unprepare()`: build a `struct ce_task`, DMA-map source/result/padding, and compute final padding and length fields.
- `sun8i_ce_hash_run()`: engine callback that submits the prepared task and copies back the digest.

## Control Flow
TFM init allocates the fallback ahash and sizes the request context so both hardware bookkeeping and fallback state fit. `digest()` first calls `sun8i_ce_hash_need_fallback()`; if the request is eligible, it chooses a flow via `sun8i_ce_get_engine_number()` and queues the request to that flow's crypto engine. The engine callback prepares DMA state, appends algorithm-specific Merkle-Damgard padding with `hash_pad()`, submits the descriptor through `sun8i_ce_run_task()`, unmaps resources, and copies the hardware digest back to `areq->result`. Non-digest APIs are thin wrappers around the fallback TFM.

## Dependencies
Uses Linux ahash internals, scatterlist helpers, DMA mapping, runtime PM from the TFM lifecycle, and the descriptor/device definitions from `sun8i-ce.h`. It depends on `sun8i_ce_core.c` for flow scheduling and task submission.

## Integration Points
- Registered from `sun8i_ce_core.c` as `md5`, `sha1`, `sha224`, `sha256`, `sha384`, and `sha512`.
- Shares `struct ce_task` formatting conventions with the cipher/RNG paths.
- Debug fallback counters feed the core debugfs stats page.

## Risks
Hardware support is digest-only in practice here; callers expecting incremental hardware hashing will silently use the fallback path. Padding logic is hand-rolled and therefore sensitive to block-size and length-field mistakes. The file assumes at most one extra SG is needed for padding, so oversized SG fanout or odd byte counts force software. DMA cleanup ordering is correct but intricate; partial mapping failures can easily regress if edited casually.

## Test/Build Signals
The strongest runtime signal is whether `digest()` requests stay on hardware instead of incrementing fallback counters. Build-time gating comes from `CONFIG_CRYPTO_DEV_SUN8I_CE_HASH`. The code logs invalid SG counts and padding overflow conditions, and the core debugfs view reports fallback reasons such as zero length, bad alignment, or excessive SG entries.
