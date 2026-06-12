# Research: sources/linux/drivers/staging/media/ipu3/ipu3.h

## Purpose
This header defines the shared IPU3 ImgU driver state, node constants, queue mapping interface, V4L2 registration functions, and utility helpers used by the IPU3 core and V4L2 implementation.

## Important APIs/Data Structures
- Node constants define the five ImgU nodes: RAW input, parameters, main output, VF output, and 3A stats.
- `struct imgu_vb2_buffer`, `struct imgu_buffer`, and `struct imgu_css_map` linkage wrap vb2 buffers for CSS DMA submission.
- `struct imgu_video_device` represents one V4L2 video/meta node and its queue state.
- `struct imgu_v4l2_subdev` stores per-pipe subdevice pads, rectangles, controls, and running mode.
- `struct imgu_media_pipe` groups nodes, dummy buffers, queue enables, media pipeline, and subdevice for a pipe.
- `struct imgu_device` is the top-level PCI/V4L2/MMU/CSS state object.
- Function declarations expose queue mapping, V4L2 registration, buffer completion, and stream control.

## Control Flow
The header has no direct runtime flow, but it defines the state transitions used elsewhere: V4L2 queues fill `imgu_video_device.buffers`, CSS queueing consumes `imgu_buffer`, interrupts complete vb2 buffers, and stream/suspend state is coordinated through `streaming`, `qbuf_barrier`, and `buf_drain_wq`.

## Dependencies
- Linux PCI and IOVA APIs.
- V4L2 controls/device and vb2 DMA-SG APIs.
- Local `ipu3-css.h` for CSS queue IDs, buffers, maps, and frame format enums.

## Integration Points
`ipu3.c` and `ipu3-v4l2.c` share this header as their contract. It also binds public V4L2-facing structures to internal CSS state and establishes queue/node constants used by media graph setup.

## Risks
Several structures depend on first-member layout (`struct vb2_v4l2_buffer` and `struct imgu_vb2_buffer`), so reordering can break container casts. Queue and node constants must remain aligned with CSS queue IDs and V4L2 node registration. Width/height limits and `imgu_bytesperline()` must match firmware expectations.

## Test/Build Signals
Compile-time users validate structure fields and function declarations. Runtime coverage comes from all IPU3 streaming paths because this header defines the shared state manipulated by probe, V4L2 setup, vb2 queueing, and ISR completion.
