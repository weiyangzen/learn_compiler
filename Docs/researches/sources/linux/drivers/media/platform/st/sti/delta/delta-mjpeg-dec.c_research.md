# Research: sources/linux/drivers/media/platform/st/sti/delta/delta-mjpeg-dec.c

## Purpose
This file implements the DELTA MJPEG decoder backend. It adapts V4L2 access units and frames to the JPEG firmware ABI, parses headers for stream information, opens/closes IPC, issues decode commands, and exposes a `struct delta_dec` named `mjpegdec`.

## Important APIs/data structures
`struct delta_mjpeg_ctx` stores parsed header state, IPC handle/shared buffer, one output frame, and formatting scratch. Internal helpers classify firmware errors, build open/decode parameter strings, open IPC, decode via IPC, and retrieve output frames. The exported integration point is `const struct delta_dec mjpegdec` with ops for open, close, get_streaminfo, get_frameinfo, decode, get_frame, setup/recycle defaults, and MJPEG/NV12 capabilities.

## Control flow
`delta_mjpeg_open` allocates private context and opens the firmware decoder. `delta_mjpeg_decode` parses the MJPEG header from the queued AU; until a valid header is available, streaminfo is unavailable. It requests a free destination frame from the core, fills firmware decode parameters with input and output physical addresses, sends the synchronous IPC decode, checks returned firmware status, marks output frame state, and increments decode counters. `delta_mjpeg_get_frame` returns the held decoded frame once, then clears it.

## Dependencies
The backend depends on `delta.h`, `delta-ipc.h`, `delta-mjpeg.h`, and `delta-mjpeg-fw.h`. It relies on `delta_mjpeg_read_header`, `delta_get_free_frame`, default frameinfo/recycle behavior, and firmware message structures.

## Integration points
`delta-v4l2.c` registers this decoder when MJPEG support is built. The V4L2 mem2mem run path calls its decode/get_frame ops, while IPC routes firmware work over rpmsg.

## Risks
Firmware ABI layout, physical address width, and shared-buffer offsets are critical. Header parsing accepts only supported MJPEG structures; malformed streams can increase stream/decode errors. Holding only one `out_frame` means get-frame sequencing must remain serialized by the core.

## Test/build signals
Build requires `CONFIG_VIDEO_STI_DELTA_MJPEG`. Runtime signals include successful firmware open, header-derived streaminfo, NV12 output frame setup, decode status `JPEG_DECODER_NO_ERROR`, and returned frames with correct dimensions and payload state.
