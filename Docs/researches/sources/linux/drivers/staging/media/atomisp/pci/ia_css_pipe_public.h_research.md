# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_pipe_public.h

## Purpose
This public header defines the host API for creating, configuring, querying, and using CSS image pipes.

## Important APIs/Data Structures
`enum ia_css_pipe_mode` and `enum ia_css_pipe_version` select pipe behavior. `struct ia_css_pipe_config` describes resolutions, outputs, DVS, digital zoom, DPC, TNR, and ISP config pointers. `struct ia_css_pipe_info` returns resolved output, shading, grid, and invalid-frame details. APIs include pipe create/destroy/info, ISP config get/set, IRQ mask get/set, buffer enqueue/dequeue, scaler LUT setup, DVS stats checks, and output frame-format override.

## Control Flow
Callers initialize defaults with `ia_css_pipe_config_defaults()`, create a pipe, optionally set ISP config or output overrides before stream start, queue/dequeue buffers while running, and destroy the pipe after stream teardown.

## Dependencies
It depends on CSS error, frame, buffer, accelerator, and shared ISP type headers.

## Integration Points
`ia_css_stream_create()` consumes arrays of public pipe handles. The V4L2 atomisp driver uses pipe info to allocate output buffers and uses queue APIs to feed firmware-owned queues.

## Risks
Many fields are mode- or platform-specific, so invalid combinations can pass compile-time checks but fail binary selection. The deprecated and optional APIs increase compatibility burden. Frame-format override is intentionally narrow and must run before stream start.

## Test/Build Signals
Compile coverage requires all public dependent headers. Runtime signals include pipe creation for all supported modes, correct output strides, IRQ mask behavior, and buffer lifecycle correctness.
