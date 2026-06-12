# Research: sources/linux/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_capture.c

## Purpose
This file implements the Sun6i ISP capture video node. It handles output format negotiation, DMA capture-buffer programming, capture state transitions, vb2 queue operations, video ioctls, pipeline PM open/release, link validation, media pad setup, and video-device registration.

## Important APIs/Data Structures
Important data includes `sun6i_isp_capture_formats` for NV12/NV21 output and `struct sun6i_isp_capture_state` with queued, pending, current, and complete buffers. Public functions expose dimensions/format, format lookup, hardware capture configuration, state update/complete/finish, setup, and cleanup.

## Control Flow
Queued buffers enter `state->queue`. `sun6i_isp_capture_state_update()` programs the next buffer address into the ISP load table and marks it pending. On PARA_LOAD, `state_complete()` promotes pending to current and completes the previous current buffer. On frame finish, `sun6i_isp_capture_finish()` increments sequence. Streaming starts the media pipeline, marks capture streaming, and calls the proc subdev `s_stream(1)`; stopping disables the proc stream, stops the pipeline, and returns queued state as errors.

## Dependencies
It depends on V4L2 ioctl/event/media-controller helpers, vb2 dma-contig memory, V4L2 format info, local proc helpers, and ISP register macros.

## Integration Points
`sun6i_isp.c` calls setup/cleanup and invokes finish from the ISR. `sun6i_isp_proc.c` calls `sun6i_isp_capture_configure()` before enabling hardware. Capture links immutably from the proc source pad.

## Risks
No cropping/scaling is supported, so capture dimensions must equal proc dimensions. Buffer completion depends on PARA_LOAD timing rather than only finish interrupts. State cleanup returns buffers as queued on start failure but errors on stop.

## Test/Build Signals
Runtime signals include a registered `sun6i-isp-capture` node, NV12/NV21 format enumeration, pipeline start invoking proc streaming, DMA buffer addresses written to the load table, and completed capture buffers with increasing sequence numbers.
