# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-meta-cap.c

## Purpose
`vivid-meta-cap.c` implements UVC-style metadata capture support for vivid webcam mode. It provides vb2 queue operations, format ioctls, and buffer filling for metadata associated with capture frames.

## Important APIs/Data Structures
Exports include `vivid_meta_cap_qops`, `vidioc_enum_fmt_meta_cap()`, `vidioc_g_fmt_meta_cap()`, and `vivid_meta_cap_fillbuff()`. The primary data structure is `struct vivid_uvc_meta_buf` from the header, written into a one-plane vb2 buffer. It also uses `struct vivid_dev`, `struct vivid_buffer`, `struct v4l2_meta_format`, and UVC stream flags.

## Control Flow
Queue setup and prepare enforce webcam mode and a buffer size equal to `sizeof(struct vivid_uvc_meta_buf)`. Queued buffers are appended to `meta_cap_active`. Start streaming delegates to `vivid_start_generating_vid_cap()` with `meta_cap_streaming`; stop delegates to the capture stop helper. Fill logic stamps sequence, nanoseconds, SOF, length, EOF/EOH/FID flags, and optional PTS/SCR fields based on controls.

## Dependencies
It depends on V4L2 common/videodev2, Linux UVC header constants, vivid core, capture kthread API, and the metadata capture header.

## Integration Points
The capture kthread calls `vivid_meta_cap_fillbuff()` for each metadata buffer. `vivid-ctrls.c` controls whether PTS and SCR generation are enabled.

## Risks
Assignments such as `meta->buf[0] = div_u64(...)` and `meta->buf[buf_off] = ...` store only one byte even though debug output treats those fields as 32-bit values; if intentional, it is subtle, and if not, metadata consumers will see truncated PTS/SCR. The code fills the whole plane with `1` before writing fields, so unused bytes are nonzero.

## Test/Build Signals
Build signals include UVC flag availability and vb2 API compatibility. Runtime checks are `VIDIOC_ENUM_FMT`/`G_FMT` for `V4L2_META_FMT_UVC`, streaming only in webcam mode, expected buffer size, and metadata flags changing with PTS/SCR controls.
