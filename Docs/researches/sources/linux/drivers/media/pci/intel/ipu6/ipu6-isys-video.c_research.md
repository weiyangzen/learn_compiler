# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-isys-video.c

## Purpose
This file implements IPU6 ISYS capture video nodes. It exposes V4L2 ioctl operations, manages pixel and metadata formats, validates media links, allocates logical firmware streams, opens/starts/stops/closes firmware streams, and tracks iWake watermark data per active capture stream.

## Important APIs/Data Structures
Important exported functions are `ipu6_isys_get_isys_format()`, `ipu6_isys_video_prepare_stream()`, `ipu6_isys_video_set_streaming()`, `ipu6_isys_fw_open()`, `ipu6_isys_fw_close()`, `ipu6_isys_setup_video()`, `ipu6_isys_video_init()`, `ipu6_isys_video_cleanup()`, stream query helpers, watermark helpers, and format-size accessors. `ipu6_isys_pfmts[]` maps V4L2 fourccs to media-bus codes, bit depth, packed depth, firmware CSS format, and metadata status.

## Control Flow
Userspace opens a video node through `video_open()`, negotiates format through ioctl handlers, requests buffers through vb2 wrappers, and starts streaming through queue callbacks. `ipu6_isys_setup_video()` discovers the remote subdev route, frame descriptor VC/data type, media pipeline, and shared `ipu6_isys_stream`. `ipu6_isys_video_set_streaming()` opens firmware, enables V4L2 subdev streams, or performs the reverse on stream-off. Firmware stream open/start and stop/close use completions updated by the ISYS ISR. Watermark helpers calculate stream data rate from frame size, hblank, link frequency, lane count, and bpp.

## Dependencies
The file depends on V4L2 ioctl, media graph, V4L2 subdev streams, vb2, IPU6 firmware ISYS ABI, CPD/SPC setup, CSI-2 helpers, queue helpers, and platform register constants.

## Integration Points
`ipu6-isys.c` registers video devices and calls cleanup; `ipu6-isys-queue.c` calls stream setup and firmware open/close; firmware responses complete stream operations; CSI-2 subdevices provide route, format, link frequency, and frame descriptor data.

## Risks
Format state is single-planar but supports both video and metadata queue types, so type changes must remain synchronized with vb2 queue state. Firmware command timeouts and stale `fwcom` state trigger `need_reset`. Stream reference counts and shared streams across multiple output queues must be balanced on every error path.

## Test/Build Signals
Build coverage requires V4L2 media-controller and IPU6 firmware definitions. Runtime signals include enumerated formats, successful media link validation, stream open/start/stop/close completions, correct metadata/video buffer sizes, and watermark updates without forced iWake disable unless pixel rate is unavailable.
