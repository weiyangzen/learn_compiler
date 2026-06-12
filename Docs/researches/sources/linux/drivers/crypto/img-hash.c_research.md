# Research: sources/linux/drivers/crypto/img-hash.c

## Purpose
This file implements an Imagination Technologies hardware hash accelerator driver. It exposes async hash algorithms for MD5, SHA1, SHA224, and SHA256, schedules requests through a single-device queue, chooses CPU or DMA feeding depending on request size, reads digests from the result queue, and falls back to software hash implementations for stateful operations.

## Important APIs/Data Structures
- `struct img_hash_dev` is the device-wide runtime state: MMIO bases, clocks, DMA channel, queue, active request, tasklets, and status flags.
- `struct img_hash_request_ctx` tracks one request’s digest buffer, DMA state, scatterlist walk state, algorithm flags, fallback request, and temporary staging buffer.
- `img_hash_digest()` is the hardware offload entry point for one-shot digest requests.
- `img_hash_handle_queue()` serializes requests through the single active hardware engine and manages backlog completion.
- `img_hash_write_via_cpu()` and `img_hash_write_via_dma()` are the two data-feeding strategies chosen by `img_hash_process_data()`.
- `img_hash_done_task()` and `img_irq_handler()` coordinate completion between interrupt context, DMA callback context, and request finalization.

## Control Flow
- Probe maps the register bank and write port, requests the IRQ, enables clocks, acquires/configures a DMA channel, adds the device to the global device list, and registers the four async hash algorithms.
- `img_hash_digest()` selects a device from the global list, initializes request-local flags and scatterlist traversal state, and enqueues the request.
- `img_hash_handle_queue()` serializes work, sets `hdev->req`, initializes the hardware via `img_hash_hw_init()`, and chooses CPU or DMA transport based on `IMG_HASH_DMA_THRESHOLD`.
- CPU mode writes the entire message buffer directly to the write port after staging it locally.
- DMA mode walks SG segments in `img_hash_dma_task()`, carefully avoiding non-word-aligned partial transfers by carrying leftover bytes into a small buffer. DMA completion calls back into `img_hash_dma_callback()`, which may schedule more DMA work or push residual bytes through the CPU path.
- IRQ completion marks output readiness when the hardware reports new results; `img_hash_done_task()` then coordinates DMA completion state, reads digest words with `img_hash_copy_hash()`, finalizes the request, and starts the next queued request.
- Stateful ahash operations (`init`, `update`, `final`, `finup`, `import`, `export`) are redirected to software fallback transforms rather than using the hardware engine, so hardware offload is only used for the `digest` fast path.

## Dependencies
- Linux async hash API, DMAengine, DMA mapping, IRQ, platform driver, clock, and scatterlist APIs.
- Software fallback hash implementations allocated by `img_hash_cra_init()` for `md5-lib`, `sha1-lib`, `sha224-lib`, and `sha256-lib`.
- Global device list and request queue logic are internal to this file; multiple devices can exist, but the transform context lazily selects from that list.

## Integration Points
- Integrates upward with the crypto API by registering four `ahash_alg` instances.
- Integrates downward with platform resources described by an OF match for `img,hash-accelerator`, two MMIO resources, one IRQ, and one DMA channel named `"tx"`.
- Integrates with suspend/resume by disabling and re-enabling the two clocks around system sleep.

## Risks
- The hardware path only implements `digest`; stateful hashing uses fallback software paths. Any caller expecting hardware acceleration for `update`/`final` style workflows will not get it.
- DMA handling is subtle because the engine lacks a per-byte-valid mask. The carry-over logic in `img_hash_dma_task()` is correctness-critical for non-4-byte-aligned SG fragments.
- The driver appears to pick the first device in the global list lazily and does not rebalance or validate hot-remove races beyond list removal.
- Request processing is single-engine and flag-heavy. Incorrect flag transitions between IRQ, DMA callback, and tasklets could deadlock the queue or finish requests prematurely.

## Test/Build Signals
- Build signals include successful registration of the platform driver and the four async hash algorithms.
- Runtime success signals include probe completion, DMA channel acquisition, and digest requests completing with `-EINPROGRESS` followed by async completion.
- Failure signals include invalid DMA SG logs, null DMA descriptor logs, IRQ warnings about unexpected states, and fallback allocation failures during algorithm init.

