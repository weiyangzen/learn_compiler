# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-lite.c

## Purpose
This file implements the FIMC-LITE camera host driver as both a V4L2 subdevice and a DMA capture video node. It receives sensor or CSIS input, can forward frames to the FIMC-IS ISP path, or capture frames directly through DMA.

## Important APIs/Data Structures
Supported formats are in `fimc_lite_formats[]`; format lookup is handled by `fimc_lite_find_format()`. Runtime state lives in `struct fimc_lite`, with `inp_frame`, `out_frame`, pending and active buffer lists, state bits, and event counters. vb2 queue operations are in `fimc_lite_qops`, and file operations in `fimc_lite_fops`.

## Control Flow
Hardware initialization validates sensor and frame formats, reads sensor hostdata, programs bus/source/window/DMA/interrupt/test pattern registers, and optionally disables DMA for ISP output. Streaming starts by resetting buffer counters, initializing hardware, marking pending state, and starting capture once active buffers exist. The IRQ handler clears interrupt status, records overflow events, handles last-capture-end stop completion, schedules pending buffers on frame start, completes active buffers on frame end, applies deferred crop/test-pattern updates, and stops capture when no pending buffers remain.

## Dependencies
The file depends on V4L2 media-controller, videobuf2 DMA-contig, runtime PM, clocks/interrupts, `fimc-lite-reg.c` helpers, common FIMC format definitions, and Exynos pipeline callbacks.

## Integration Points
The media-device driver registers the FIMC-LITE subdev and creates links from sensors or CSIS into its sink and from its source pads to a DMA video node and the ISP. `fimc_pipeline_call()` opens, closes, and streams the upstream pipeline. Sensor bus information arrives through `v4l2_get_subdev_hostdata()`.

## Risks
The driver has two output modes, DMA and ISP FIFO, so open and streaming paths must respect `out_path` to avoid conflicting users. IRQ-driven buffer movement relies on list state and spinlock discipline. Reinitialization during suspend returns active buffers differently than normal stop. The hardware does not scale, so crop and compose constraints must remain synchronized.

## Test/Build Signals
Validation should cover direct DMA capture and FIMC-LITE-to-ISP paths, MIPI and parallel sensor hostdata, format/crop/compose negotiation, suspend/resume with queued buffers, overflow counters, and stream stop timeout behavior.
