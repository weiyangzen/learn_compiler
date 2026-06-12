# Research: sources/linux/drivers/media/common/videobuf2/videobuf2-v4l2.c

## Purpose
`videobuf2-v4l2.c` adapts the generic vb2 core to V4L2 userspace ABI semantics. It validates and translates `struct v4l2_buffer` data, exposes ioctl and file-operation helpers for V4L2 drivers, manages queue ownership, adds V4L2 event polling, and integrates vb2 buffers with the media request API.

## Important APIs/Data Structures
- Exported buffer APIs include `vb2_querybuf`, `vb2_reqbufs`, `vb2_prepare_buf`, `vb2_create_bufs`, `vb2_qbuf`, `vb2_dqbuf`, `vb2_streamon`, `vb2_streamoff`, `vb2_expbuf`, `vb2_find_buffer`, `vb2_queue_init_name`, `vb2_queue_init`, `vb2_queue_release`, and `vb2_queue_change_type`.
- Exported ioctl helpers include `vb2_ioctl_reqbufs`, `vb2_ioctl_create_bufs`, `vb2_ioctl_prepare_buf`, `vb2_ioctl_querybuf`, `vb2_ioctl_qbuf`, `vb2_ioctl_dqbuf`, `vb2_ioctl_streamon`, `vb2_ioctl_streamoff`, `vb2_ioctl_expbuf`, and `vb2_ioctl_remove_bufs`.
- Exported fop helpers include `vb2_fop_mmap`, `vb2_fop_release`, `_vb2_fop_release`, `vb2_fop_read`, `vb2_fop_write`, `vb2_fop_poll`, optional `vb2_fop_get_unmapped_area`, and `vb2_video_unregister_device`.
- Media request helpers are `vb2_request_validate` and `vb2_request_queue`.
- `static const struct vb2_buf_ops v4l2_buf_ops` bridges vb2 core and V4L2 buffer fields through verify, init, fill-user, fill-vb2, and timestamp-copy callbacks.

## Control Flow
- `vb2_queue_init_name()` validates V4L2 timestamp flags, sets `q->buf_ops` to `v4l2_buf_ops`, derives multiplanar/output/copy-timestamp queue flags from `q->type`, enables the poll compatibility quirk, optionally names the queue, and delegates to `vb2_core_queue_init()`.
- `vb2_fill_vb2_v4l2_buffer()` validates output lengths/data offsets, copies USERPTR/DMABUF/MMAP plane addressing into `vb2_v4l2_buffer`, handles bytesused defaults and zero-bytesused compatibility, filters flags, and records output field/timecode metadata.
- `vb2_queue_or_prepare_buf()` validates buffer type and memory, verifies multiplanar plane arrays, handles cache hints, fills the internal V4L2 buffer copy, and validates media request fd mode for QBUF.
- `vb2_reqbufs()` and `vb2_create_bufs()` verify memory type, normalize memory flags/capabilities, determine requested plane sizes from V4L2 format, and call vb2 core allocation APIs.
- `vb2_qbuf()` resolves the target buffer, validates/updates V4L2 metadata and request state, calls `vb2_core_qbuf()`, then drops any temporary request reference.
- `vb2_dqbuf()` delegates to `vb2_core_dqbuf()`, records last-buffer-dequeued for capture queues, and clears `V4L2_BUF_FLAG_DONE` before returning to userspace.
- The ioctl helpers retrieve `struct video_device` from the file, enforce queue ownership through `vb2_queue_is_busy()`, update `queue->owner` on successful allocation/file I/O starts, and call the direct vb2 helpers.
- The fop helpers wrap mmap/read/write/poll/release with the queue or video-device lock, perform file-I/O ownership, and release the queue when the owner closes.
- `vb2_request_validate()` prepares all request objects that provide prepare hooks and unwinds on failure; `vb2_request_queue()` queues request objects safely because buffers can complete during queueing.

## Dependencies
- Uses Linux device, error, freezer, kthread, mm, module, poll, scheduler, and slab APIs.
- Depends on V4L2 headers for device, file handle, events, common helpers, and media-device request integration.
- Depends on `<media/videobuf2-v4l2.h>` and vb2 core APIs implemented in `videobuf2-core.c`.

## Integration Points
- V4L2 drivers can directly use the ioctl/fop helpers in their `v4l2_ioctl_ops` and `v4l2_file_operations`.
- `videobuf2-core.c` calls the local `v4l2_buf_ops` to copy and verify user-visible buffer data.
- Media-controller request users rely on request fd validation here and buffer object operations in the core.
- Memory backends are selected by drivers through `q->mem_ops`; this layer exposes their capabilities through V4L2 buffer capability flags.

## Risks
- V4L2 ABI validation is strict: wrong type, memory model, missing planes array, bad bytesused/data_offset, or bad request state returns errors before core queueing.
- Queue ownership is file-private-data based. Incorrect driver open/release setup can cause false `-EBUSY` or allow conflicting users.
- Zero `bytesused` on output is compatibility-sensitive. `allow_zero_bytesused` changes whether zero is preserved or expanded to full buffer length.
- Request API use cannot be mixed with direct QBUF mode, and output request queues require `buf_out_validate` plus `buf_request_complete`.
- `vb2_find_buffer()` linearly scans all possible buffers by copied timestamp, which can be inefficient for very large queues.
- `vb2_video_unregister_device()` takes an extra device reference before unregistering; caller expectations around queue cleanup must match this ordering.

## Test/Build Signals
- Build coverage should resolve all exported V4L2 helper symbols and compile both ioctl and fop users.
- Runtime tests should exercise single-planar and multiplanar buffer paths, MMAP/USERPTR/DMABUF, cache hint capability filtering, queue ownership across duplicated/opened files, file-I/O read/write fallback, event polling, media request validation/queueing, and last-buffer `V4L2_BUF_FLAG_LAST` handling.
- Useful failure signals include `file io in progress`, `queue requires requests`, `queue uses requests`, `invalid request_fd`, and plane length verification errors.
