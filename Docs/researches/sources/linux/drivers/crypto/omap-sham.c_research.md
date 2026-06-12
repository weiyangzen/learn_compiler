# Research: sources/linux/drivers/crypto/omap-sham.c

## Purpose
Implements the OMAP SHAM hash/HMAC accelerator driver for MD5, SHA1, SHA224, SHA256, SHA384, and SHA512 variants across OMAP2/4/5 generations. It coordinates crypto-engine queueing, SG buffering/alignment, DMA or CPU-fed block transfer, and software fallback for short or unsupported cases.

## Important APIs/Data Structures
- `struct omap_sham_reqctx`: per-request digest buffer, buffered tail bytes, SG walk state, total/offset counters, and mode flags.
- `struct omap_sham_ctx`: transform context holding fallback shash and optional HMAC base context.
- `struct omap_sham_hmac_ctx`: stores base shash plus ipad/opad.
- `struct omap_sham_dev`: hardware instance with queue, engine, DMA channel, MMIO base, polling flag, and `done_task`.
- `struct omap_sham_pdata`: SoC-specific digest copy, control write, trigger, poll, IRQ callback, register offsets, and supported algorithm tables.
- Key functions:
  - request lifecycle: `omap_sham_init()`, `omap_sham_update()`, `omap_sham_final()`, `omap_sham_finup()`, `omap_sham_digest()`
  - engine path: `omap_sham_prepare_request()`, `omap_sham_hash_one_req()`, `omap_sham_update_req()`, `omap_sham_final_req()`
  - transfer paths: `omap_sham_xmit_cpu()`, `omap_sham_xmit_dma()`
  - completion/fallback: `omap_sham_done_task()`, `omap_sham_finish_req()`, `omap_sham_finish_hmac()`

## Control Flow
- Algorithm entry points initialize `omap_sham_reqctx`, selecting digest mode and seeding HMAC buffer state if needed.
- `omap_sham_update()` either buffers small data in `ctx->buffer` or enqueues an update operation to the crypto engine.
- Engine callback `omap_sham_hash_one_req()` calls `omap_sham_prepare_request()`, which merges any buffered prefix bytes, aligns SGs, and decides how much data to defer in software for the tail.
- Data transfer chooses CPU polling (`omap_sham_xmit_cpu()`) for small/fallback-sized chunks or DMA (`omap_sham_xmit_dma()`) for larger aligned chunks.
- IRQs or DMA callbacks only set state bits and queue `done_task`; the workqueue decides when both data transfer and output readiness are complete.
- `omap_sham_finish_req()` copies intermediate hash state from hardware, handles “huge” multi-pass requeueing, performs HMAC outer-hash finalization when required, drops PM runtime references, and finalizes the engine request.
- Final-only fast paths use the fallback shash when the buffered message is smaller than the configured `fallback_sz`.

## Dependencies
- Uses Linux crypto engine, ahash API, HMAC helpers, scatterwalk, DMAengine, PM runtime, sysfs, workqueues, and platform/OF resource handling.
- Allocates fallback shash transforms per algorithm and per HMAC base algorithm.
- Hardware generation differences are abstracted through `omap_sham_pdata`.

## Integration Points
- Registers large families of `ahash_engine_alg` instances for plain hash and HMAC variants depending on OMAP generation.
- Exposes sysfs knobs `queue_len` and `fallback` to tune queue depth and minimum hardware-worthy request size.
- Cooperates with global `sham.dev_list` round-robin selection for multi-instance systems.

## Risks
- The state machine is flag-heavy; mismatched bits between CPU/DMA/huge/final paths can strand requests or double-finish them.
- SG alignment code duplicates some logic rather than using `omap-crypto.c`, increasing maintenance risk.
- Short-message fallback and HMAC special-casing are subtle; wrong `bufcnt`/`digcnt` handling would produce valid-looking but incorrect digests.
- Some paths use polling and timeout loops; hardware stalls become synchronous delays.

## Test/Build Signals
- Probe logs hardware revision and registers algorithm sets based on matched pdata.
- Successful import/export support is wired during probe by assigning `alg->export/import` and `statesize`.
- Functional signals include correct zero-length handling, HMAC correctness on OMAP2 vs OMAP4/5, and large multi-chunk DMA hashing with requeue.
