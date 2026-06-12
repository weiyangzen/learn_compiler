# Research: sources/linux/drivers/media/platform/ti/davinci/vpif_display.c

## Purpose
This file implements the DaVinci VPIF V4L2 display/output frontend. It exposes video output devices, manages vb2 DMA-contig output buffers, routes outputs to encoder/filter subdevices, programs VPIF display channels, supports SD standards and DV timings, and rotates output buffers from the interrupt handler.

## Important APIs/Data Structures
The implementation uses `struct vpif_device`, `struct channel_obj`, `struct common_obj`, `struct video_obj`, and `struct vpif_disp_buffer` from `vpif_display.h`. It consumes `vpif_params` and the shared mode table/functions from `vpif.h`. `video_qops` defines vb2 queue behavior; `vpif_ioctl_ops` exposes output format, output selection, standard, DV timing, streaming, mmap, poll, and log-status ioctls.

## Control Flow
Buffer setup mirrors capture: one plane, at least three buffers, expected size, and 8-byte-aligned Y/C offsets for video output. `vpif_start_streaming()` optionally sets the output clock through platform data, programs VPIF mode registers with `vpif_set_video_params()` for channel 2 or 3, chooses an address callback, removes the initial buffer from the queue, writes its field addresses, enables interrupts, enables display channels, and optionally enables clipping. Stop disables channels and interrupts and marks active/queued buffers as errors.

The IRQ handler uses channel status for channels 2/3. In progressive mode it completes the previous displayed buffer after the first interrupt and programs the next queued buffer. In interlaced mode it ignores the first interrupt, synchronizes field ID with hardware, completes frames on even fields, and schedules a new frame on odd fields when the current frame is fully in use.

Ioctls enumerate and set output nodes, map configured outputs to subdevices, set subdevice routing, select SD standards, enumerate/query/set DV timings, and update the stored pixel format/resolution. Display output format is fixed to planar YUV422 (`V4L2_PIX_FMT_YUV422P`) in this driver.

## Dependencies
The file depends on Linux interrupt/module/platform APIs, V4L2 ioctl/core, videobuf2 DMA-contig via the header, platform data from DaVinci VPIF types, and shared VPIF register helpers. Optional platform callbacks include `set_clock()` and output routing/clock configuration.

## Integration Points
The shared `vpif` platform driver can instantiate `vpif_display`. Encoder/filter subdevices are selected by Kconfig or platform configuration and are driven through V4L2 subdevice calls such as `s_std_output`, `s_std`, `s_routing`, and DV timing operations. The display frontend uses exported VPIF core register functions to program channel timing and buffer addresses.

## Risks
Only one object type is enabled (`VPIF_NUMOBJECTS` is one), while comments indicate VBI/HBI support is not complete. `ycmux_mode` is global, which can complicate concurrent channel behavior. The fixed output format and SD-focused standard update path may reject otherwise valid configurations. Interrupt field synchronization is sensitive to missed or unexpected VPIF FID transitions.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_VIDEO_DAVINCI_VPIF_DISPLAY`, videobuf2 DMA-contig, and optional selected subdevices. Runtime signals include video output node registration, `VIDIOC_ENUMOUTPUT`, standard/DV timing set success, clock callback success, queued buffers displayed and completed by interrupts, and clean stream-off cleanup.
