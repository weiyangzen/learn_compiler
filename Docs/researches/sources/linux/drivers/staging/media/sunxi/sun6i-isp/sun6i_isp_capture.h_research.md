# Research: sources/linux/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp_capture.h

## Purpose
This header declares the Sun6i ISP capture component's formats, state, video-node container, limits, and public helper functions.

## Important APIs/Data Structures
It defines capture node name and width/height limits, `struct sun6i_isp_capture_format`, `struct sun6i_isp_capture_state`, and `struct sun6i_isp_capture`. Public declarations cover dimension/format accessors, format lookup, hardware configuration, state update/complete/finish, setup, and cleanup.

## Control Flow
No executable flow exists in the header. It describes the state machine used by `sun6i_isp_capture.c`: queued buffers move through pending/current/complete around ISP parameter-load and frame-finish interrupts.

## Dependencies
It depends on V4L2 device types and the shared `struct sun6i_isp_device` forward declaration.

## Integration Points
Included by `sun6i_isp.h`, `sun6i_isp.c`, `sun6i_isp_proc.c`, and `sun6i_isp_capture.c`. The core ISR calls the declared state and finish helpers.

## Risks
The `#undef current` avoids collision with a macro named `current`; this is a sign that field naming is exposed to kernel macro hazards. State access requires correct locking in implementation.

## Test/Build Signals
Build validates declarations against implementation. Runtime validation comes through capture streaming and buffer state transitions.
