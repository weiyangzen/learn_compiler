# Research: sources/linux/drivers/media/platform/ti/davinci/vpif_capture.c

## Purpose
This file implements the DaVinci VPIF V4L2 capture frontend. It exposes capture video devices, manages vb2 DMA-contig buffers, routes inputs to decoder/sensor subdevices, handles SDTV and DV timings, programs VPIF channels through `vpif.c`, and services capture interrupts.

## Important APIs/Data Structures
Primary objects are `struct vpif_device`, `struct channel_obj`, `struct common_obj`, `struct video_obj`, and `struct vpif_cap_buffer` from `vpif_capture.h`. The driver uses `vpif_params` and the shared `vpif_ch_params[]` mode table from `vpif.h`. `video_qops` provides vb2 queue operations. `vpif_ioctl_ops` exposes querycap, input selection, capture format, standard, DV timing, streaming, mmap, poll, and log-status ioctls.

## Control Flow
Buffer setup enforces one plane, at least three buffers, expected `sizeimage`, and aligned luma/chroma field offsets. `vpif_start_streaming()` configures input channel mode through platform data, starts the selected subdevice stream, calls `vpif_set_video_params()`, chooses the proper channel address programming function, pulls the first buffer from the DMA queue, writes its field addresses, enables frame interrupts, and starts channel 0, channel 1, or both for Y/C non-mux modes. Stop disables channels and interrupts, stops the subdevice stream, and returns active/queued buffers as errors.

The IRQ handler checks the channel interrupt bit, then rotates buffers differently for progressive and interlaced modes. Progressive capture completes the current frame after the first interrupt and schedules the next queued buffer. Interlaced capture ignores the first interrupt, synchronizes local field ID with hardware FID, completes buffers on even fields, and schedules the next buffer on odd fields when safe.

Format and routing ioctls map platform-configured inputs to subdevices, set subdevice routing, query/set analog standards, negotiate DV timings, and derive VPIF mode/timing fields. Raw Bayer capture can bypass the shared mode table by filling raw capture mode values from the requested pixel format.

## Dependencies
The file depends on V4L2 ioctl/core APIs, V4L2 async notifier, OF graph/fwnode support, videobuf2 DMA-contig, TVP514x/media-bus definitions, platform data from `media/davinci/vpif_types.h`, and shared VPIF core functions/register helpers from `vpif.h`.

## Integration Points
The shared VPIF core instantiates this platform driver on DT systems with endpoints, or board code may provide platform data directly. Input routing uses platform callbacks such as `setup_input_channel_mode()` and `setup_input_path()`. Subdevices are registered through the V4L2 async notifier and then exposed through the capture video nodes.

## Risks
The driver relies on platform data for input tables, subdevice names, routing values, and optional setup callbacks. Buffer rotation assumes the DMA queue is non-empty at key points; vb2 minimum buffers reduce but do not eliminate state bugs. The global `ycmux_mode` is shared across channels. Format handling supports a narrow set of formats (`NV16`, `SBGGR8`, `SGRBG10`) and contains special-case media-bus code handling.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_VIDEO_DAVINCI_VPIF_CAPTURE`, `V4L2_FWNODE`, and `VIDEOBUF2_DMA_CONTIG`. Runtime signals include `/dev/video*` registration, input enumeration, successful subdevice async binding, valid `VIDIOC_S_STD` or `VIDIOC_S_DV_TIMINGS`, buffer alignment acceptance, interrupts advancing buffers, and clean stream-off buffer cleanup.
