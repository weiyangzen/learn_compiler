# Research: sources/linux/drivers/media/pci/cobalt/cobalt-v4l2.c

## Purpose
Implements the Cobalt V4L2 userspace API, VB2 queue operations, video input/output streaming setup, format/timing/input/output/EDID ioctls, diagnostics, and registration of video and ALSA nodes.

## Important APIs/Data Structures
Exports `cobalt_nodes_register` and `cobalt_nodes_unregister`. Important static units are VB2 ops (`cobalt_qops`), ioctl ops (`cobalt_ioctl_ops` and empty debug-only ops), file operations for capture/output/dummy nodes, stream setup helpers (`cobalt_enable_input`, `cobalt_enable_output`, `cobalt_start_streaming`, `cobalt_stop_streaming`), and node registration via `cobalt_node_register`.

## Control Flow
VB2 setup sizes one plane from stream stride and height. Buffer init allocates an Omnitek descriptor list and maps the buffer scatterlist. Queueing loopbacks and chains descriptors under `irqlock`. Streaming configures input packers/freewheel/clock-loss/video-measure blocks or output syncgen/CPLD pixel clock, starts event counters, and starts DMA from the first queued buffer. Stop ends descriptor chains, waits for DMA completion or aborts, clears hardware blocks, and returns all queued buffers as errors. Ioctls delegate timing/EDID/status calls to ADV subdevices and maintain stream geometry/pixel format.

## Dependencies
Depends on V4L2, VB2 DMA-SG, ADV7604/ADV7842 subdev APIs, Cobalt CPLD/IRQ/Omnitek/ALSA helpers, and all Cobalt FPGA register-map headers.

## Integration Points
Called by core probe after subdevice creation. It registers video devices for non-audio streams, ALSA devices for non-dummy audio streams, and uses stream metadata populated by `cobalt_stream_struct_init`. IRQ code completes buffers queued here.

## Risks
The file contains a duplicated `static int cobalt_g_fmt_vid_cap` line in the inspected source, which would be a compile error unless this repository intentionally stores malformed samples. Streaming correctness depends on descriptor chain mutation under spinlock and on enough queued buffers. Output clock programming can fail for unsupported timings. Dummy nodes intentionally expose minimal ioctls.

## Test/Build Signals
Build should catch the duplicated function line and any missing VB2/V4L2 symbols. Runtime signals include `/dev/video*` node registration, V4L2 compliance for capture/output ioctls, successful MMAP/USERPTR/DMABUF streaming, EDID/timing operations, ALSA node creation for audio streams, and meaningful `VIDIOC_LOG_STATUS`.
