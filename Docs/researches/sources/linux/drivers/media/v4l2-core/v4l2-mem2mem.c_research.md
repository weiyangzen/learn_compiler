# Research: sources/linux/drivers/media/v4l2-core/v4l2-mem2mem.c

## Purpose
This file implements the V4L2 memory-to-memory framework for drivers that process OUTPUT buffers into CAPTURE buffers using videobuf2 queues. It centralizes queue bookkeeping, job scheduling, ioctl/file-operation helpers, media-controller entity registration, request API queuing, and encoder/decoder drain state.

## Important APIs/Data Structures
The private `struct v4l2_m2m_dev` stores the current context, job queue, spinlock, work item, queue flags, driver callbacks, optional media-controller entities, and a kref. Public contexts are `struct v4l2_m2m_ctx` and `struct v4l2_m2m_queue_ctx` from the V4L2 mem2mem API. Important exported functions include buffer helpers (`v4l2_m2m_next_buf()`, `v4l2_m2m_buf_remove()`), scheduler helpers (`v4l2_m2m_try_schedule()`, `v4l2_m2m_job_finish()`), queue/ioctl helpers (`v4l2_m2m_qbuf()`, `v4l2_m2m_streamon()`), lifecycle helpers (`v4l2_m2m_init()`, `v4l2_m2m_ctx_init()`), request helpers, and command helpers for stateful/stateless codecs.

## Control Flow
Driver probe typically calls `v4l2_m2m_init()` with `device_run` and optional callbacks. Per-open state is created with `v4l2_m2m_ctx_init()`, which initializes source and capture vb2 queues using a driver-supplied callback. Buffers enter ready queues via `v4l2_m2m_buf_queue()`. `v4l2_m2m_try_schedule()` checks both queues are streaming, buffers are available or buffered, the context is not aborted, and optional `job_ready` passes; it queues the context and runs the first pending job if hardware is idle. Completion calls remove the current job, finish buffers, wake waiters, and schedule follow-up work. Streamoff cancels queued or running jobs, releases vb2 streaming state, clears ready queues, and wakes waiters.

## Dependencies
The file depends on videobuf2, V4L2 device/file-handle/event helpers, media requests, optional media-controller support, spinlocks, wait queues, workqueues, and kernel krefs. It assumes drivers call the framework from their vb2 callbacks and hardware completion paths in the documented order.

## Integration Points
M2M codec, scaler, and post-processing drivers use this file as their common framework. The exported ioctl wrappers plug into `v4l2_ioctl_ops`; file-operation wrappers plug into `v4l2_file_operations`. Optional media-controller registration models the device as source, processing, and sink entities linked to a V4L video interface. Request queuing supports stateless codec controls by queuing all request objects and scheduling the owning context afterward.

## Risks
Scheduling correctness depends on `v4l2_m2m_job_finish()` or `v4l2_m2m_buf_done_and_job_finish()` being called exactly once for each started job. Held capture buffers and timestamp-copy logic are subtle and require drivers advertising `VB2_V4L2_FL_SUPPORTS_M2M_HOLD_CAPTURE_BUF` to use the combined buffer-done helper. Drain handling uses `last_src_buf`, `next_buf_last`, `is_draining`, and `has_stopped`; missing driver callbacks can leave userspace waiting for LAST/EPIPE semantics. CAPTURE mmap offsets are biased by `DST_QUEUE_OFF_BASE`, so callers must preserve the adjusted offsets returned by query/qbuf/dqbuf paths.

## Test/Build Signals
Build signals include compiling with and without `CONFIG_MEDIA_CONTROLLER` and without MMU support for the alternate unmapped-area helper. Runtime tests should cover multi-instance scheduling fairness, streamon order, streamoff while running, request-backed OUTPUT buffers, held CAPTURE buffers, encoder/decoder STOP and START commands, poll behavior, mmap offset separation, and media entity cleanup after registration failures.
