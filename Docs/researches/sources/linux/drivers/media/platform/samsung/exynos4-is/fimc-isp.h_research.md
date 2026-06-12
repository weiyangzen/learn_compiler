# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-isp.h

## Purpose
This header defines the public ISP subdevice and ISP video-capture data model for the Exynos4 FIMC-IS ISP block. It centralizes format limits, pad indices, state bits, controls, frame metadata, and function prototypes shared by ISP source files.

## Important APIs/Data Structures
Key structures are `struct fimc_isp_frame`, `struct fimc_isp_ctrls`, `struct isp_video_buf`, `struct fimc_is_video`, and `struct fimc_isp`. Important constants include ISP pad IDs, source/sink width and height limits, CAC margins, request-buffer limits, and `FIMC_ISP_MAX_PLANES`. The exported functions include subdev create/destroy, IRQ handling, control create/delete, and format lookup.

## Control Flow
The header does not implement runtime flow, but its state bits define how `fimc-isp-video.c` sequences buffer preparation and streaming. Pad constants define how `fimc-isp.c` routes sink input, FIFO source output, and DMA source output through the media graph.

## Dependencies
It depends on Linux platform, locking, V4L2, media-entity, videobuf2, media-bus, and Exynos FIMC interface definitions. It forward-declares `struct fimc_is` to avoid a heavier dependency cycle.

## Integration Points
`struct fimc_isp` is embedded in the larger FIMC-IS device object and is registered into the top-level media graph by `media-dev.c`. The `struct fimc_is_video` member bridges the ISP subdev to an optional V4L2 capture video node.

## Risks
The header allows up to 32 requested buffers but only defines `FIMC_ISP_MAX_BUFS` as 4 for stored buffer pointers, making consistency with vb2 request limits important. `ctrl_to_fimc_isp()` ignores its macro argument and uses `ctrl`, which works only when the caller variable is named that way.

## Test/Build Signals
Build coverage should include both ISP DMA capture enabled and disabled. Compile warnings around macro usage, array bounds, and state-bit consumers are useful signals because this header defines contracts relied on by multiple compilation units.
