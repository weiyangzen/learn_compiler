# Research: sources/linux/drivers/cxl/core/trace.c

## Purpose
`trace.c` is the tracepoint instantiation unit for the CXL core trace definitions. It does not contain logic of its own; it exists so that the `TRACE_EVENT` macros declared in `trace.h` generate concrete tracepoint code exactly once.

## Important APIs/Data Structures
- `#define CREATE_TRACE_POINTS`
- Inclusion of local `trace.h`

## Control Flow
- The file’s only job is compile-time generation:
  - include base CXL headers,
  - define `CREATE_TRACE_POINTS`,
  - include `trace.h`,
  - let the tracepoint infrastructure emit the backing symbols.
- There is no runtime function entry in this file.

## Dependencies
- Kernel tracepoint infrastructure.
- Local `trace.h` for all event declarations.
- Core CXL headers for the referenced types.

## Integration Points
- Every CXL core component that calls `trace_cxl_*()` helpers depends on this compilation unit being linked in.
- `ras.c` and event/poison reporting paths are the major runtime producers for these tracepoints.

## Risks
- The main risk is build/linkage related: multiple instantiation units or missing inclusion would break tracepoint symbol generation.
- Because the file has no runtime logic, operational issues usually surface as tracepoint build failures rather than runtime bugs.

## Test/Build Signals
- Build-only signal: successful compilation and linkage of generated tracepoint symbols.
- Runtime signal comes from tracefs/perf visibility of the events declared in `trace.h`.
