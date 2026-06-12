# Research: sources/linux/drivers/gpu/drm/v3d/v3d_trace_points.c

## Purpose
Instantiates the V3D tracepoints declared in `v3d_trace.h` in exactly one translation unit.

## Important APIs/Data Structures
- Defines `CREATE_TRACE_POINTS` before including `v3d_trace.h` when sparse checker is not active.

## Control Flow
- The file includes `v3d_drv.h`, then conditionally expands tracepoint definitions so generated trace symbols are emitted by the build.

## Dependencies
- Depends on Linux tracepoint macro conventions and the V3D trace header.

## Integration Points
- Links the tracepoint symbols referenced by V3D submit, scheduler, IRQ, cache, and reset code.

## Risks
- Multiple instantiation units would create duplicate symbols; omitting this file would leave trace calls unresolved or disabled at link time.

## Test/Build Signals
- Build signal is successful object generation with trace symbols.
- Runtime signal is registered V3D trace events in tracing/debugfs.
