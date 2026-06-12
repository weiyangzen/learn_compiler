# Research: sources/linux/drivers/gpu/drm/vc4/vc4_trace_points.c

## Purpose
Instantiates the VC4 tracepoints declared in `vc4_trace.h`. It exists so tracepoint definitions are emitted exactly once in the driver build.

## Important APIs/Data Structures
- `CREATE_TRACE_POINTS`: enables definition generation in the included trace header.
- `#ifndef __CHECKER__`: skips tracepoint generation for sparse/checker-style analysis.
- Includes `vc4_drv.h` before `vc4_trace.h` so driver and DRM types are available.

## Control Flow
There is no runtime control flow. During compilation, defining `CREATE_TRACE_POINTS` before including `vc4_trace.h` causes Linux trace infrastructure to generate tracepoint objects for all VC4 events.

## Dependencies
- Local `vc4_drv.h` and `vc4_trace.h`.
- Linux trace generation machinery reached through `vc4_trace.h`.

## Integration Points
- Must be compiled into the same module/object set as tracepoint call sites.
- Provides backing definitions for wait, submit, and IRQ trace events used by other VC4 files.

## Risks
- Defining tracepoints in more than one translation unit would cause duplicate symbols; omitting this file would cause unresolved tracepoint references.
- The `__CHECKER__` guard means static-analysis builds may not validate generated tracepoint code.

## Test/Build Signals
- Link success is the primary signal: exactly one translation unit should define VC4 tracepoints.
- Runtime signal is that the `vc4` trace events can be enabled through ftrace/perf without missing-symbol issues.
