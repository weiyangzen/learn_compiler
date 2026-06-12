# Research: sources/linux/drivers/gpu/drm/v3d/v3d_trace.h

## Purpose
Defines V3D tracepoint event schemas for job submission, interrupts, CPU jobs, cache clean operations, and GPU reset activity.

## Important APIs/Data Structures
- `TRACE_EVENT()` definitions cover CL submit ioctls, BCL/RCL/TFU/CSD IRQs, TFU/CSD submits, CPU job lifecycle, cache clean begin/end, and reset begin/end.
- Trace entries store DRM minor index, queue-specific sequence numbers, control-list addresses, CSD registers, or CPU job type as appropriate.

## Control Flow
- Including this header without `CREATE_TRACE_POINTS` declares tracepoints; including it from `v3d_trace_points.c` with `CREATE_TRACE_POINTS` instantiates them.
- Scheduler and submit code call generated `trace_v3d_*` helpers around ioctl entry, hardware submission, IRQ completion, CPU work, cache work, and reset.

## Dependencies
- Depends on Linux tracepoint infrastructure, `struct drm_device`, standard integer types, and the trace include path configuration.

## Integration Points
- Used by `v3d_sched.c`, `v3d_submit.c`, IRQ code, reset code, and the tracepoint instantiation unit.
- Provides observability to ftrace/perf tooling without affecting normal control flow when disabled.

## Risks
- Tracepoint field layouts are ABI-like for tracing tools, so renames or semantic changes can break scripts.
- Trace callsites dereference `dev->primary->index`; callers must pass initialized DRM devices.

## Test/Build Signals
- Build signal is successful tracepoint generation from this header.
- Runtime signal is presence of `v3d:*` events under kernel tracing facilities.
