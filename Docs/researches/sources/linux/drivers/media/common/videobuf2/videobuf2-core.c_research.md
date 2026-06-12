# Research: sources/linux/drivers/media/common/videobuf2/videobuf2-core.c

## Purpose
`videobuf2-core.c` implements the media buffer queue core used below V4L2 and DVB-facing helpers. It owns the generic `struct vb2_queue` lifecycle: buffer allocation, memory-model verification, prepare/queue/dequeue state transitions, stream on/off, mmap/export by offset cookie, blocking poll/read/write emulation, request API binding, and the internal kthread mode used by `videobuf2-dvb.c`.

## Important APIs/Data Structures
- Exported queue and buffer APIs include `vb2_core_reqbufs`, `vb2_core_create_bufs`, `vb2_core_prepare_buf`, `vb2_core_qbuf`, `vb2_core_dqbuf`, `vb2_core_streamon`, `vb2_core_streamoff`, `vb2_core_queue_init`, `vb2_core_queue_release`, `vb2_core_poll`, `vb2_mmap`, `vb2_core_expbuf`, `vb2_read`, `vb2_write`, `vb2_thread_start`, and `vb2_thread_stop`.
- The core operates on `struct vb2_queue`, `struct vb2_buffer`, and `struct vb2_plane` from the vb2 public headers. Queue state is tracked with `queued_list`, `done_list`, `done_lock`, `done_wq`, `owned_by_drv_count`, `streaming`, `start_streaming_called`, `queued_count`, `memory`, request-mode flags, and file/thread I/O pointers.
- Memory backends are accessed through `q->mem_ops`; driver callbacks are accessed through `q->ops`; subsystem-specific buffer translation is handled through `q->buf_ops`.
- `struct vb2_fileio_data` and `struct vb2_fileio_buf` implement read/write compatibility over streaming buffers. `struct vb2_threadio_data` drives callback-based streaming for DVB helper use.
- Buffer states are explicit: `DEQUEUED`, `IN_REQUEST`, `PREPARING`, `QUEUED`, `ACTIVE`, `DONE`, and `ERROR`.

## Control Flow
- `vb2_core_queue_init()` validates driver-supplied queue configuration, caps `max_num_buffers` to the mmap offset encoding limit, initializes lists/locks/waitqueues, sets default buffer struct size, and derives DMA direction from queue direction.
- `vb2_core_reqbufs()` tears down existing buffers when needed, verifies memory type and coherency flags, calls driver `queue_setup`, allocates `struct vb2_buffer` storage and per-plane memory through `mem_ops->alloc`, then records the count returned to userspace.
- `vb2_core_create_bufs()` adds buffers to an existing compatible queue or initializes a new queue similarly to `REQBUFS`, using requested plane sizes when supplied by the caller.
- Buffer preparation enters through `vb2_core_prepare_buf()` or `vb2_core_qbuf()`. `__buf_prepare()` dispatches by memory model: MMAP reuses existing memory, USERPTR pins/reacquires userspace memory through `get_userptr`, and DMABUF obtains/attaches/maps external dma-bufs. It then performs driver validation/preparation and memory cache preparation.
- `vb2_core_qbuf()` enforces request-vs-direct-qbuf mode, binds buffers to media requests when requested, adds direct buffers to `queued_list`, and passes them to the driver immediately if streaming has started. If enough queued buffers exist after `STREAMON`, it calls `vb2_start_streaming()`.
- Drivers complete active buffers by calling `vb2_buffer_done()`, which finishes memory synchronization, moves completed buffers to `done_list`, drops driver ownership, unbinds request objects, traces, and wakes waiters.
- `vb2_core_dqbuf()` waits for a completed buffer unless nonblocking, verifies user plane arrays through `buf_ops`, calls driver `buf_finish`, fills user-visible data, removes the buffer from the queued list, returns it to `DEQUEUED`, and releases any request reference.
- `vb2_core_streamon()` prepares streaming and starts the driver only after the minimum queued-buffer threshold is met. `vb2_core_streamoff()` and `__vb2_queue_cancel()` stop driver streaming, reclaim active buffers, reset request and queued state, finish prepared buffers, and wake waiters.
- `vb2_mmap()` decodes the V4L2-style offset cookie into buffer and plane indices, validates access mode and length, then delegates mapping to `mem_ops->mmap`. `vb2_core_expbuf()` exports MMAP buffers through `mem_ops->get_dmabuf`.
- File I/O (`vb2_read`/`vb2_write`) lazily allocates MMAP buffers, maps them to kernel virtual addresses, performs copy_to/from_user, and cycles buffers through qbuf/dqbuf. Thread I/O wraps the same file-I/O setup in a kthread loop.

## Dependencies
- Includes Linux core facilities for memory management, polling, waitqueues, kthreads, freezing, module metadata, and slab allocation.
- Depends on `<media/videobuf2-core.h>` for queue/buffer contracts and `<media/v4l2-mc.h>` for media-controller request interactions.
- Imports DMA_BUF namespace because DMABUF attach/map/export operations are used through vb2 memory backends.
- Uses tracepoints from `<trace/events/vb2.h>` for queue/buffer state events.

## Integration Points
- `videobuf2-v4l2.c` wraps these core APIs in V4L2 buffer, ioctl, fop, poll, and request helpers.
- Memory implementations in `videobuf2-dma-contig.c`, `videobuf2-dma-sg.c`, and `videobuf2-vmalloc.c` provide the `struct vb2_mem_ops` callbacks invoked here.
- Drivers integrate by filling `struct vb2_queue`, `struct vb2_ops`, and optional per-plane allocation devices before queue initialization.
- `videobuf2-dvb.c` uses `vb2_thread_start()`/`vb2_thread_stop()` to feed completed buffers into the DVB software demux.
- Media request integration is through `media_request_object_bind`, `media_request_object_unbind`, and the local `vb2_core_req_ops`.

## Risks
- Queue state is highly order-dependent. Driver callbacks must return active buffers on failed `start_streaming()` and during `stop_streaming()`; the core warns and forcefully reclaims buffers when this contract is violated.
- USERPTR and DMABUF paths reacquire memory if userspace changes addresses, fds, or lengths. Error paths must release partially acquired planes and request references correctly.
- `waiting_in_dqbuf` protects duped-fd blocking waits, but mistakes in lock ordering or missed wakeups can cause `-EBUSY`, stalls, or wakeup races.
- MMAP offset cookies encode buffer and plane indices; changes to `VIDEO_MAX_PLANES`, `PAGE_SHIFT`, or max buffer limits must preserve the encoding assumptions.
- Request API mode and direct QBUF mode are mutually exclusive; mixed use returns errors and can surprise callers if ownership state is not reset by streamoff/release.
- File I/O emulation supports only single-plane buffers and starts streaming implicitly, so drivers need to account for file-I/O ownership and cleanup.

## Test/Build Signals
- Build coverage requires `VIDEOBUF2_CORE` users and successful linkage of exported `vb2_core_*`, `vb2_mmap`, `vb2_read`, `vb2_write`, and thread APIs.
- Runtime signals include successful V4L2 `REQBUFS`/`CREATE_BUFS`/`QBUF`/`STREAMON`/`DQBUF`/`STREAMOFF`, poll readiness, mmap and DMABUF export, USERPTR reacquire, and media-request queueing.
- Debugging can enable the module `debug` parameter and `CONFIG_VIDEO_ADV_DEBUG` to count callback balance and print state transitions.
- Regression tests should include failed `start_streaming()` cleanup, streaming cancellation with active buffers, duped fd blocking `DQBUF`, file-I/O read/write fallback, and request-vs-qbuf mode rejection.
