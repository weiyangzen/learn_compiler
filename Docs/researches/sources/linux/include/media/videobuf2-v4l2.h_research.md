# Research: sources/linux/include/media/videobuf2-v4l2.h

## Purpose
This header adapts the generic videobuf2 core to the V4L2 userspace ABI. It defines the V4L2-specific buffer wrapper and declares helpers for V4L2 ioctl handlers, file operations, queue initialization, request validation, polling, mmap, and video-device unregister cleanup.

## Important APIs and Data Structures
`struct vb2_v4l2_buffer` embeds `struct vb2_buffer` and adds V4L2 flags, field order, timecode, sequence, request fd, held-capture state, and `vb2_plane` storage. `to_vb2_v4l2_buffer()` casts from core to V4L2 wrapper. Main wrappers include `vb2_reqbufs()`, `vb2_create_bufs()`, `vb2_prepare_buf()`, `vb2_qbuf()`, `vb2_dqbuf()`, `vb2_streamon()`, `vb2_streamoff()`, `vb2_expbuf()`, `vb2_queue_init()`, `vb2_queue_init_name()`, `vb2_queue_release()`, `vb2_poll()`, and `vb2_queue_change_type()`. It also exposes `vb2_ioctl_*`, `vb2_fop_*`, `vb2_video_unregister_device()`, and request helpers.

## Control Flow
Drivers initialize a `vb2_queue` with V4L2 type, memory modes, callbacks, and memory ops, then call `vb2_queue_init()` or the named variant. V4L2 ioctl callbacks can delegate directly to `vb2_ioctl_*`, which verify ownership/type/memory, translate `struct v4l2_buffer` fields into vb2 state, and call core helpers. File operations delegate mmap/read/write/poll/release to `vb2_fop_*`.

## Dependencies
The header depends on Linux V4L2 uAPI definitions and `videobuf2-core.h`. Compile-time checks require `VB2_MAX_FRAME` and `VB2_MAX_PLANES` to match `VIDEO_MAX_FRAME` and `VIDEO_MAX_PLANES`.

## Integration Points
This is the normal driver-facing API for V4L2 capture, output, mem2mem, and request-aware drivers. It connects `struct video_device`, `struct media_device`, V4L2 ioctl/file-operation tables, media requests, and the vb2 core queue.

## Risks
Queue ownership rules can reject access from another file handle if drivers mix helper and custom ioctl paths incorrectly. Request fd handling requires a valid media device and request ops. Held capture buffers are subsystem-flag dependent. Type changes are only valid before buffers make the queue busy.

## Test and Build Signals
Build coverage should include V4L2, media request API, and non-MMU paths if relevant. Runtime signals include successful V4L2 conformance for REQBUFS/CREATE_BUFS/QBUF/DQBUF/STREAMON/OFF/EXPBUF, correct poll/mmap behavior, queue ownership enforcement, request validation/queueing, and clean streamoff during video-device unregister.
