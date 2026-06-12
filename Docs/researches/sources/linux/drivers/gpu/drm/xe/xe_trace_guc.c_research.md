# Research: sources/linux/drivers/gpu/drm/xe/xe_trace_guc.c

## Purpose
Instantiates GuC-specific Xe tracepoints declared in `xe_trace_guc.h`.

## Important APIs/Data Structures
- Defines `CREATE_TRACE_POINTS`.
- Includes `xe_trace_guc.h` outside sparse checker builds.

## Control Flow
The file has no executable driver logic. Its compile-time role is to cause tracepoint storage and registration code to be generated for GuC CT flow-control, CTB, and engine-activity events.

## Dependencies
Depends on Linux tracepoint code generation and the declarations in `xe_trace_guc.h`.

## Integration Points
Provides the concrete definitions for generated `trace_xe_guc_*()` hooks used by GuC communication and activity accounting paths.

## Risks
Tracepoint instantiation must remain unique. Removing or excluding this file from the build would leave GuC tracepoint callers unresolved.

## Test/Build Signals
Successful linkage is the main build signal. Runtime tracing should expose `xe_guc_ct_*`, `xe_guc_ctb_*`, and `xe_guc_engine_activity` events.
