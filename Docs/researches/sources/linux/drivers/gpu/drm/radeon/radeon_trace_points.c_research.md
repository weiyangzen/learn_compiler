# Research: sources/linux/drivers/gpu/drm/radeon/radeon_trace_points.c

## Purpose
- Instantiates the Radeon tracepoints declared in `radeon_trace.h`.
- Provides the single translation unit that defines generated tracepoint storage and functions.

## Important APIs/Data Structures
- Defines `CREATE_TRACE_POINTS` before including `radeon_trace.h`.
- Includes `<drm/radeon_drm.h>` and `radeon.h` so tracepoint prototypes see Radeon and DRM types.
- No local functions or data structures are introduced.

## Control Flow
- Compilation of this file expands the tracepoint definitions once.
- Other files include `radeon_trace.h` without `CREATE_TRACE_POINTS` and call the generated trace functions.

## Dependencies
- Depends entirely on the Linux tracepoint include convention and the declarations in `radeon_trace.h`.
- Depends on Radeon driver type definitions made visible by `radeon.h`.

## Integration Points
- Links tracepoint definitions used by semaphore, VM, fence, BO, and command submission code.
- Missing this object from a build would leave tracepoint call sites unresolved.

## Risks
- `CREATE_TRACE_POINTS` must appear before the trace header and in only one C file for this trace system.
- Header include order must keep all tracepoint-referenced types visible.
- This file has no runtime guards; tracepoint correctness depends on `radeon_trace.h`.

## Test/Build Signals
- Build success is the primary signal: duplicate definitions or unresolved tracepoint symbols point directly at this file/header pairing.
- Runtime signal is the availability of the `radeon:*` trace events.
