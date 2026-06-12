# Research: sources/linux/include/media/videobuf2-core.h

## Purpose
This header defines the core videobuf2 queueing framework shared by media subsystems. It abstracts buffer lifecycle, memory backends, queue state, driver callbacks, file/thread I/O emulation, media-request integration, mmap/poll behavior, and stream start/stop sequencing without binding the core to a specific userspace ABI.

## Important APIs and Data Structures
`enum vb2_memory`, `enum vb2_io_modes`, and `enum vb2_buffer_state` describe memory models, queue access methods, and buffer states. `struct vb2_mem_ops` defines allocator operations for MMAP, USERPTR, and DMABUF paths. `struct vb2_plane` stores per-plane memory metadata; `struct vb2_buffer` stores common buffer state, indices, planes, timestamps, request objects, and queue linkage. `struct vb2_ops` contains driver callbacks for queue setup, buffer validation/preparation, streaming, and queueing. `struct vb2_queue` is the main queue object, with public configuration fields and private state lists, counters, locks, wait queues, request flags, and file I/O state.

## Control Flow
Drivers allocate and initialize a `vb2_queue`, install `ops`, `mem_ops`, `buf_ops`, type, and I/O modes, then call `vb2_core_queue_init()`. Userspace-facing wrappers call core functions to request buffers, create buffers, prepare or queue buffers, start streaming, dequeue completed buffers, export DMABUF fds, and stream off. Driver hardware completion returns buffers through `vb2_buffer_done()`. Queue release stops streaming, frees memory, and resets queue state.

## Dependencies
The header depends on Linux mm, mutex, poll, dma-buf, bitops, media request objects, and frame-vector support. It is intentionally below V4L2-specific wrappers, but its comments reference V4L2 buffer types and ioctls as a common caller.

## Integration Points
Subsystem wrappers such as videobuf2-v4l2 and videobuf2-dvb translate ABI objects into `vb2_buffer` operations. Memory backend headers provide concrete `vb2_mem_ops`. Device drivers implement `vb2_ops` and use queue helpers from file operations, ioctl handlers, interrupt handlers, suspend/resume paths, and request API callbacks.

## Risks
Most failures come from invalid queue setup, mismatched memory mode and allocator callbacks, returning buffers in illegal states, forgetting to return all active buffers during stream stop, or racing queue release against blocking dequeue. Request API flags (`uses_qbuf`, `uses_requests`, `supports_requests`, `requires_requests`) must remain mutually consistent.

## Test and Build Signals
Build coverage should include MMAP, USERPTR, DMABUF, request API, and debug configurations. Runtime signals include balanced start/stop callbacks, successful buffer allocation and mmap, correct nonblocking dequeue behavior, no leaked driver-owned buffers on streamoff, poll wakeups when buffers complete, and `vb2_queue_error()` causing expected `-EIO`/poll error behavior.
