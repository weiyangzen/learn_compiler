# Research: sources/linux/drivers/media/platform/sunxi/sun6i-csi/sun6i_csi_capture.c

## Purpose
This file implements the sun6i CSI capture video node, vb2 queue, V4L2 ioctls, format validation, hardware capture configuration, and buffer state machine.

## Important APIs/Data Structures
Key tables are `sun6i_csi_capture_formats` and `sun6i_csi_capture_format_matches`. The capture state tracks `queue`, `pending`, `current`, `complete`, sequence, streaming, and setup flags. Important APIs include vb2 DMA-contig, V4L2 mem/ioctl helpers, media link validation, and regmap writes to FIFO and size registers.

## Control Flow
Queued buffers enter a software list. `sun6i_csi_capture_state_update` programs the next queued buffer into hardware as pending. VSYNC calls complete/update to rotate pending to current and complete the previous current buffer. Frame-done increments the sequence. `start_streaming` starts the media pipeline, marks streaming, and starts the bridge subdev; `stop_streaming` stops the bridge, clears streaming, stops the pipeline, and returns buffers.

## Dependencies
It depends on bridge helpers for current input dimensions and media-bus format, register macros for FIFO/size/buffer length programming, and V4L2 format-info helpers for plane layout.

## Integration Points
`sun6i_csi_capture_setup` registers the `/dev/video*` node and links bridge source to video sink. Link validation enforces no scaling/cropping, legal input/output format combinations, and exact raw matches where needed.

## Risks
The queue is single-planar even for multi-plane pixel layouts, so plane offsets are computed inside one contiguous buffer. The VSYNC-driven buffer rotation assumes hardware timing matches the software pending/current model. Format support is broad, so link validation is the main guard against illegal conversions.

## Test/Build Signals
Useful signals are `VIDIOC_ENUM_FMT`, successful link validation in media pipelines, clean vb2 buffer completion under IRQs, correct sequence increments, and no queued-buffer leaks on stream errors.
