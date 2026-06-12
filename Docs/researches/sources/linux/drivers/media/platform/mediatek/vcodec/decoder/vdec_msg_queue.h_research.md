# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec_msg_queue.h

## Purpose

This header declares the LAT/core queue data model and APIs for split MediaTek decoder pipelines. It defines the reusable queue contexts, LAT buffer objects, aggregate message queue state, and the codec callback type for core-stage decode.

## Important APIs/Data Structures

- `NUM_BUFFER_COUNT` fixes the LAT buffer pool size at three.
- `core_decode_cb_t` is the callback signature invoked by core work for one LAT buffer.
- `enum core_ctx_status` records whether the core list is empty, queued for work, or decode-done.
- `struct vdec_msg_queue_ctx` wraps a ready queue, wait queue, spinlock, queue count, and hardware index.
- `struct vdec_lat_buf` carries auxiliary DMA buffers, copied timestamp info, source request pointer, codec-private data, context pointer, callback, LAT/core list nodes, and flush-marker state.
- `struct vdec_msg_queue` owns the LAT buffer pool, UBE WDMA memory and pointers, core work item, LAT/core contexts, counters, flush state, empty flush buffer, and context pointer.

## Control Flow

- Callers initialize the queue with `vdec_msg_queue_init()`, which also initializes the two queue contexts.
- LAT hardware code uses `vdec_msg_queue_dqbuf(&lat_ctx)` to obtain an available buffer and later `vdec_msg_queue_qbuf(&core_ctx)` to hand it to core.
- Core work uses the callback in `vdec_lat_buf` and recycles the buffer back to `lat_ctx`.
- Flush and teardown use `vdec_msg_queue_wait_lat_buf_full()` and `vdec_msg_queue_deinit()`.

## Dependencies

- Includes Linux scheduler, semaphore, slab, and videobuf2 V4L2 buffer headers.
- Forward-declares MediaTek decoder context/device types to avoid pulling full driver definitions into the header.
- Uses `struct mtk_vcodec_mem`, `struct media_request`, and hardware index constants provided by included or transitive MediaTek headers.

## Integration Points

- Consumed by stateless decoder backends that need asynchronous LAT/core separation.
- `ts_info` and `src_buf_req` preserve V4L2 buffer metadata across the split pipeline.
- `private_data` lets each codec carry per-frame syntax/VSI data without changing the queue core.

## Risks

- The queue contract assumes `private_size` matches the backend's per-frame context type.
- `hardware_index` controls which list node is used; mismatches can corrupt the LAT or core list.
- `NUM_BUFFER_COUNT` is a fixed latency/throughput tradeoff and flush logic assumes that exact pool size.
- The header exposes internal fields, so users can bypass helper functions and violate locking or counter invariants.

## Test/Build Signals

- Build validates all queue users against the callback and structure definitions.
- Runtime signals include stable LAT/core counts, no stuck waiters in `ready_to_use` or `core_dec_done`, and correct timestamp propagation from source to capture buffers.
