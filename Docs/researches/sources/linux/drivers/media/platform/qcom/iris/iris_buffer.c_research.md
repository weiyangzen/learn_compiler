# Research: sources/linux/drivers/media/platform/qcom/iris/iris_buffer.c

## Purpose
`iris_buffer.c` owns Iris buffer sizing, internal DMA buffer lifetime, queue submission, deferred-buffer handling, and vb2 completion for user buffers. It bridges V4L2/vb2 buffer objects, driver `struct iris_buffer` metadata, and firmware buffer commands exposed through `core->hfi_ops`.

## Important APIs/data structures
Key exported APIs are `iris_get_buffer_size()`, `iris_get_internal_buffers()`, `iris_create_internal_buffers()`, `iris_queue_internal_buffers()`, `iris_queue_buffer()`, `iris_destroy_*_internal_buffers()`, `iris_alloc_and_queue_persist_bufs()`, `iris_alloc_and_queue_input_int_bufs()`, `iris_queue_deferred_buffers()`, `iris_vb2_buffer_done()`, and `iris_vb2_queue_error()`. The file manipulates `struct iris_buffer`, `struct iris_buffers`, per-instance `inst->buffers[]`, vb2/v4l2-m2m source and destination queues, and platform internal-buffer tables.

## Control flow
Buffer size queries dispatch by decoder/encoder domain and `enum iris_buffer_type`, using NV12, QC08C/UBWC, decoder bitstream, and encoder bitstream formulas. Internal buffer setup first fills per-type size/count from platform callbacks, then allocates write-combined DMA buffers and links them into `inst->buffers[type].list`. Queueing calls `hfi_ops->session_queue_buf()` and flips buffer attributes from deferred to queued. Release and destroy paths either ask firmware to release queued internal buffers or force-free them during teardown. vb2 completion finds the queued v4l2-m2m buffer by index, restores metadata, sets payload/sequence/last/error flags, and calls `v4l2_m2m_buf_done()`.

## Dependencies
The file depends on media core APIs (`videobuf2-v4l2`, `v4l2-mem2mem`, `v4l2-event`), DMA allocation APIs, `iris_instance.h`, `iris_power.h`, and VPU buffer helpers from `iris_vpu_buffer.h`.

## Integration points
It is called by stream-on/off and response handlers when buffers must be allocated, queued, released, or returned to userspace. HFI gen1/gen2 command ops consume its `iris_buffer` fields, while HFI response handlers update attributes before calling `iris_vb2_buffer_done()`.

## Risks
Buffer flags are a small state machine; missed `BUF_ATTR_QUEUED`, `BUF_ATTR_DEFERRED`, or `BUF_ATTR_PENDING_RELEASE` transitions can leak DMA memory, double-complete vb2 buffers, or queue stale internal buffers. Size formulas encode hardware alignment requirements and can break ABI-visible `sizeimage` if changed casually. Some destroy paths intentionally skip queued buffers unless forced, so firmware response loss can delay reclamation.

## Test/build signals
Build coverage should include this driver with both decoder and encoder enabled. Runtime signals include successful REQBUFS/STREAMON/STREAMOFF, correct `sizeimage` for NV12 and QC08C, no vb2 queue error on normal decode/encode, EOS event delivery, and no DMA leaks across dynamic resolution change and close.
