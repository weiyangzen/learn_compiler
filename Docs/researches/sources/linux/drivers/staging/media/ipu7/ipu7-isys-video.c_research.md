# Research: sources/linux/drivers/staging/media/ipu7/ipu7-isys-video.c

## Purpose
This file implements IPU7 ISYS V4L2 capture video nodes and firmware stream configuration. It exposes capture formats and ioctls, validates media links, selects/shared firmware streams by CSI source and virtual channel, builds firmware stream/pin configuration, opens/starts/stops/closes firmware streams, and registers video devices.

## Important APIs/Data Structures
- `ipu7_isys_pfmts[]` maps V4L2 pixel formats to bits-per-pixel, media-bus codes, and firmware frame formats.
- `ipu7_isys_get_isys_format()` resolves a pixel format, defaulting to the first raw format.
- `ipu7_isys_video_prepare_stream()` resets per-stream sequence state and binds source entity/CSI receiver.
- `ipu7_isys_video_set_streaming()` coordinates firmware stream start/stop with upstream subdevice stream enable/disable.
- `ipu7_isys_fw_open()` and `ipu7_isys_fw_close()` reference-count runtime PM and firmware open/close.
- `ipu7_isys_setup_video()` discovers remote routing, frame descriptor VC/DT, media pipeline, and `ipu7_isys_stream`.
- `ipu7_isys_video_init()` and cleanup register/unregister the video device and its media pad.

## Control Flow
Format ioctls enumerate supported pixel formats, clamp dimensions, compute 64-byte-aligned stride, and include extra `sizeimage` overshoot for DMA safety. Stream setup starts from a connected video pad, resolves the remote CSI2 subdev route, gets the external source entity, reads or synthesizes CSI2 frame descriptor data, starts the media pipeline, and obtains a shared stream for the selected VC. Firmware stream start allocates a firmware message buffer, fills `ipu7_insys_stream_cfg` input/output pins for every queue in the stream, sends `STREAM_OPEN`, waits for completion, then sends `STREAM_START_AND_CAPTURE` with an initial buffer set. Stop flushes, disables upstream subdev streams, closes firmware, and updates stream-open accounting.

## Dependencies
The file depends on V4L2 video/media/vb2 APIs, runtime PM, IPU7 firmware ISYS helpers, firmware ABI definitions, buttress TSC helpers for timestamp conversion, the queue and subdevice layers, and platform data for DMA overshoot.

## Integration Points
`ipu7-isys.c` creates all capture video nodes and links them to CSI2 source pads. `ipu7-isys-queue.c` calls setup, prepare, firmware open/close, and streaming transitions through this file. `isys_isr_one()` completes firmware command waits by completing stream open/start/stop/close completions. CSI2 frame descriptor parsing is delegated to `ipu7_isys_csi2_get_remote_desc()`.

## Risks
Firmware stream lifetime is split across queue start/stop and video stream helpers, so ref-count and completion errors can leak firmware-open state or close too early. `ipu7_isys_get_isys_format()` silently defaults unknown formats to the first raw format, making validation dependent on ioctl paths. Link validation and setup assume one stream id on video links. The start path opens firmware before enabling upstream streaming, so cleanup must stop firmware if subdevice enable fails.

## Test/Build Signals
Build checks ioctl and media entity operation signatures. Runtime signals include valid `v4l2-ctl --list-formats`, successful media link validation, correct stream VC/DT grouping for multi-VC sensors, firmware open/start/flush/close completions within `FW_CALL_TIMEOUT_JIFFIES`, and clean runtime PM reference balance after streamoff.
