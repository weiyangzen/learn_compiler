# Research: sources/linux/drivers/gpu/drm/armada/armada_trace.h

## Purpose
`armada_trace.h` defines trace events for Armada DRM interrupt handling and overlay-plane activity.

## Important APIs/Data Structures
- `TRACE_SYSTEM armada` names the trace subsystem.
- `TRACE_EVENT(armada_drm_irq)` records CRTC pointer and IRQ status.
- `TRACE_EVENT(armada_ovl_plane_update)` records plane, CRTC, framebuffer, destination rectangle, and source rectangle.
- `TRACE_EVENT(armada_ovl_plane_work)` records deferred overlay work context.

## Control Flow
The header expands into tracepoint declarations for normal include sites and into definitions when included from `armada_trace.c` with `CREATE_TRACE_POINTS`.

## Dependencies
It depends on `linux/tracepoint.h` and forward declarations for DRM CRTC, framebuffer, and plane types. `TRACE_INCLUDE_PATH` points back to the Armada driver source directory.

## Integration Points
`armada_overlay.c` emits overlay update traces, and interrupt code can emit `armada_drm_irq`.

## Risks
Tracepoint prototypes must match call sites. Source rectangle fields are 16.16 fixed-point values but are printed after shifting, so tracing consumers should account for that presentation.

## Test/Build Signals
Compile with tracepoints enabled, then verify event availability under the `armada` trace system and capture overlay updates during plane movement or scaling.
