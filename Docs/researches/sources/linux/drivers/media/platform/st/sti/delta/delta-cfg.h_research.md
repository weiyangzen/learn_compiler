# Research: sources/linux/drivers/media/platform/st/sti/delta/delta-cfg.h

## Purpose
This header centralizes DELTA decoder limits, defaults, buffer-count policy, and runtime PM timing.

## Important APIs/data structures
Important constants include minimum and maximum dimensions, width/height alignment, default frame/stream formats, maximum resolution, maximum queued access units, frame smoothing and DPB limits, private frame size, autosuspend delay, and maximum decoder count.

## Control flow
There is no executable flow. The values guide V4L2 format negotiation, vb2 queue sizing, default context initialization, decoder registration bounds, and frame pool sizing.

## Dependencies
The header depends on V4L2 pixel format constants such as `V4L2_PIX_FMT_NV12`, `V4L2_PIX_FMT_MJPEG`, and `VIDEO_MAX_FRAME` when legacy frame sizing is selected by preprocessor conditions.

## Integration points
`delta.h` includes this file, making its constants available to the V4L2 frontend, decoder implementations, and IPC users. `delta-v4l2.c` uses these values for alignment, max access units, default formats, frame counts, and autosuspend setup.

## Risks
Changing these constants alters user-visible negotiation and internal allocation sizes. Incorrect maximum frame counts can starve decoders or overrun fixed arrays. Alignment values must remain compatible with firmware output and DMA buffer layout.

## Test/build signals
Compile-time use appears through array sizes and format calculations. Runtime validation should cover minimum/default formats, max dimension rejection, aligned NV12 output allocation, `DELTA_MAX_AUS` queue clamping, and autosuspend behavior.
