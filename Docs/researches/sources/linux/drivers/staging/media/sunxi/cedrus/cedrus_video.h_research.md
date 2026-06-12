# Research: sources/linux/drivers/staging/media/sunxi/cedrus/cedrus_video.h

## Purpose
This header declares Cedrus V4L2 video-layer types and functions used by the core driver and control validation.

## Important APIs/Data Structures
`struct cedrus_format` describes a pixel format, direction mask, and required capability bits. The header declares `cedrus_ioctl_ops`, queue initialization, format preparation, and reset helpers for capture/output formats.

## Control Flow
No runtime flow exists in the header. It lets `cedrus.c` bind ioctl ops and mem2mem queue initialization, and lets `cedrus.c` reset capture format after HEVC bit-depth changes.

## Dependencies
It relies on `struct cedrus_ctx`, `struct vb2_queue`, `struct v4l2_pix_format`, and `struct v4l2_ioctl_ops` from Cedrus/V4L2 headers included by users.

## Integration Points
`cedrus.c` includes this header for video-device setup and control validation. `cedrus_video.c` provides the implementation.

## Risks
The format reset helpers mutate context state; callers must ensure queues are not in an incompatible busy state. Mismatched declarations would break module linkage.

## Test/Build Signals
Successful Cedrus compilation validates this interface. Runtime validation comes from default formats being set on open and reset after HEVC bit-depth negotiation.
