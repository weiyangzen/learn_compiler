# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec_msg_queue.c

## Purpose

This file implements the LAT/core message queue used by split MediaTek decoder hardware. It owns the pool of LAT buffers, the UBE/transcode working memory, queueing between LAT and core stages, core workqueue execution, flush synchronization, and per-buffer auxiliary memory allocation.

## Important APIs/Data Structures

- `vdec_msg_queue_init()` initializes queue contexts, allocates the UBE WDMA buffer, allocates `NUM_BUFFER_COUNT` LAT buffers and private per-frame state, then queues all LAT buffers as available.
- `vdec_msg_queue_qbuf()` and `vdec_msg_queue_dqbuf()` enqueue/dequeue `vdec_lat_buf` objects on LAT or core lists.
- `vdec_msg_queue_update_ube_rptr()` and `vdec_msg_queue_update_ube_wptr()` update shared UBE read/write pointers under the LAT queue lock.
- `vdec_msg_queue_wait_lat_buf_full()` injects an empty last-frame marker into the core queue and waits for core work to report flush completion.
- `vdec_msg_queue_core_work()` is the worker that dequeues core buffers, runs the codec-supplied `core_decode` callback, recycles buffers to the LAT queue, and reschedules if core work remains.

## Control Flow

- Initialization sets up separate `lat_ctx` and `core_ctx`, atomics for each list count, and `core_dec_done` wait queue.
- LAT stage code dequeues from `lat_ctx`; when LAT work completes, it queues the buffer into `core_ctx`.
- Queueing to `core_ctx` schedules `core_work` if no core work is already marked queued.
- The worker clears the queued flag, dequeues one core buffer, handles a last-frame flush marker specially, otherwise powers `MTK_VDEC_CORE`, sets the current context, invokes `lat_buf->core_decode()`, powers down, and returns the buffer to `lat_ctx`.
- Deinit frees WDMA, per-buffer error/slice/AV1 buffers, private data, and cancels core work when the queue was initialized.

## Dependencies

- Uses Linux lists, spinlocks, atomics, wait queues, and workqueues.
- Allocates MediaTek DMA memory via `mtk_vcodec_mem_alloc()` and frees via `mtk_vcodec_mem_free()`.
- Calls decoder PM/context helpers from `mtk_vcodec_dec_pm.h` and device workqueue state in `mtk_vcodec_dec_drv.h`.
- Uses AV1 constants through the included decoder driver headers when allocating AV1-specific LAT buffers.

## Integration Points

- Used by stateless split decoders such as VP9 and AV1 to pass LAT output to a core decode callback.
- The queue embeds codec-private data in each LAT buffer, sized by the caller.
- UBE read/write pointers are consumed by codec backends to avoid overwriting data that core has not consumed.
- Flush integrates with codec `flush()` paths through `vdec_msg_queue_wait_lat_buf_full()`.

## Risks

- Queue/list operations use distinct list nodes for LAT and core; wrong `hardware_index` or double queueing can corrupt lists or counters.
- The core work status flag is manipulated under locks in some paths but tested outside locks in others, so scheduling changes must preserve ordering carefully.
- Flush waits without a timeout after queuing the empty LAT buffer; a lost core worker wakeup can hang the caller.
- Initialization is idempotent based on `wdma_addr.size`; partial allocation failures rely on deinit to clean up correctly.
- Buffer-size selection for UBE depends on current picture dimensions and may be insufficient if dimensions later exceed the initial class without reinitialization.

## Test/Build Signals

- Build validates the LAT/core queue contract against decoder context definitions.
- Runtime tests should cover three-buffer steady-state decode, core queue rescheduling, flush while core work is pending, and deinit with pending or already-drained work.
- Debug logs for list counts, UBE pointers, and flush completion are useful indicators of queue health.
- AV1 paths should verify `rd_mv_addr` and `tile_addr` allocation in addition to common VP9/H.264 LAT buffers.
