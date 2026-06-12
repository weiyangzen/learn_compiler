# Research: sources/linux/drivers/media/test-drivers/visl/visl-video.c

## Purpose
`visl-video.c` implements the V4L2 ioctl, format negotiation, videobuf2 queue, and media request validation behavior for the VISL virtual stateless decoder. It defines the supported coded formats, allowed decoded formats, default formats, TPG initialization, and mem2mem queue setup.

## Important APIs/Data Structures
The central exported data is `visl_coded_fmts[]` plus `num_coded_fmts`, mapping each coded pixel format to frame-size constraints, required stateless control bundle, and supported decoded formats. Supported coded formats include FWHT, MPEG-2, VP8, VP9, H.264, HEVC, and AV1. Decoded formats are normally NV12 and YUV420, with an extended enumeration path adding P010.

The main exported APIs are `visl_ioctl_ops`, `visl_queue_init()`, `visl_set_default_format()`, and `visl_request_validate()`. Internal helpers include `visl_set_current_codec()`, `visl_tpg_init()`, format reset/try/set functions, `visl_queue_setup()`, streaming start/stop, buffer prepare/queue/cleanup, and request completion.

## Control Flow
On context initialization, `visl_set_default_format()` resets the coded OUTPUT format to the first coded format and derives a CAPTURE format, then initializes the test pattern generator. Format ioctls enumerate coded OUTPUT formats and decoded CAPTURE formats, clamp dimensions to the active coded format constraints, enforce one plane for coded OUTPUT, and update the active codec and CAPTURE format when OUTPUT format changes.

`visl_queue_init()` creates OUTPUT and CAPTURE vb2 queues using vmalloc memory. OUTPUT supports media requests and mem2mem held capture buffers. Streaming resets per-queue sequence counters and captures stream start time for CAPTURE. Stop streaming returns queued buffers with error and clears debugfs bitstream blobs when retention is disabled.

`visl_request_validate()` finds the request's buffer context, requires exactly one buffer in the request, and delegates the rest to vb2 request validation.

## Dependencies
The file depends on V4L2 ioctl helpers, V4L2 events, V4L2 mem2mem, videobuf2-vmalloc, videobuf2-v4l2, the V4L2 test pattern generator, debugfs cleanup hooks, and control bundles from `visl-core.c`.

## Integration Points
`visl-core.c` exposes `visl_ioctl_ops` through the video device and passes `visl_queue_init()` into mem2mem context creation. `visl-dec.c` consumes the formats, active codec, queue sequence counters, and TPG state initialized here. `visl-debugfs.c` cleanup is invoked on streamoff.

## Risks
The CAPTURE format is constrained by the active OUTPUT coded format, so changing OUTPUT while CAPTURE is busy is rejected; mistakes here can break userspace negotiation. `visl_buf_prepare()` uses `fmt.pix` while the driver mostly stores multiplanar formats, so format-size consistency matters. Request validation enforces one buffer per request, matching stateless decode expectations but rejecting other request shapes.

## Test/Build Signals
Runtime validation includes correct `VIDIOC_ENUM_FMT`, `TRY_FMT`, `S_FMT`, `REQBUFS`, request queueing, streamon/streamoff, and generated CAPTURE frames. Build signals include successful references to all V4L2 stateless pixel formats and control bundles.
