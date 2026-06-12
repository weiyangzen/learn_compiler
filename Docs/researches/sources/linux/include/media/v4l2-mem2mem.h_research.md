# Research: sources/linux/include/media/v4l2-mem2mem.h

## Purpose
`v4l2-mem2mem.h` declares the V4L2 memory-to-memory framework for devices that consume source buffers and produce destination buffers, such as codecs and image processors. It provides job scheduling, per-file contexts, dual vb2 queues, ready-buffer helpers, draining state, ioctl/file-operation helpers, request support, and optional media-controller registration.

## Important APIs/Data Structures
`struct v4l2_m2m_ops` supplies `device_run`, optional `job_ready`, and optional `job_abort`. `struct v4l2_m2m_queue_ctx` wraps a `vb2_queue`, ready-buffer list, spinlock, ready count, and buffered flag. `struct v4l2_m2m_ctx` is per file handle and stores queue lock, frame/drain/stop state, current device pointer, capture/output queue contexts, scheduler queue node, job flags, finished wait queue, and driver private data. `struct v4l2_m2m_buffer` embeds `vb2_v4l2_buffer` plus list linkage.

APIs cover scheduling (`v4l2_m2m_try_schedule()`), job completion, buffer completion, suspend/resume, buffer ioctls, streaming, encoder/decoder commands, poll, mmap, device/context init and release, ready-buffer query/peek/remove/iterate helpers, metadata copy, request queueing, and ready-made ioctl/fop wrappers.

## Control Flow
A driver initializes a per-driver `v4l2_m2m_dev` in probe with callbacks, creates a per-open `v4l2_m2m_ctx` with queue initialization, stores it on the file handle, and queues buffers through vb2. Scheduling requires ready source and destination buffers and streaming enabled unless buffering or custom `job_ready` permits otherwise. When the scheduler calls `device_run`, the driver starts hardware and later calls `v4l2_m2m_job_finish()` or `v4l2_m2m_buf_done_and_job_finish()`.

## Dependencies
The header includes `media/videobuf2-v4l2.h` and uses file, poll, vm area, media request, video device, media-controller, and V4L2 encoder/decoder command structures from included dependencies.

## Integration Points
It integrates with `v4l2_fh.m2m_ctx`, vb2 queues and buffers, V4L2 ioctl callbacks, `poll()`/`mmap()` file operations, media requests, media-controller entities, and codec-style draining commands. The ioctl helpers can be assigned directly in `v4l2_ioctl_ops` for standard M2M behavior.

## Risks
`device_run` is required and must eventually be matched by a job-finish call. `job_ready` must not sleep. Abort callbacks should stop hardware asynchronously but still finish the job. Slicing support and held capture buffers require `v4l2_m2m_buf_done_and_job_finish()`. Ready queues are spinlock-protected; manual list operations must respect locking. Buffered queues and `ignore_cap_streaming` relax normal scheduling and require careful driver-side readiness checks.

## Test/Build Signals
Tests should cover source/destination queue selection by buffer type, scheduling only when ready, custom `job_ready`, job abort, streamon/streamoff state updates, draining and LAST buffer marking, held capture buffers for stateless decoders, poll readability/writability, mmap offset routing, metadata copy, request queueing, suspend/resume behavior, and media-controller enabled/disabled builds.
