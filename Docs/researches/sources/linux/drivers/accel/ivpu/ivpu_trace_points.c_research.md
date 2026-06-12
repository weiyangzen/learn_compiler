# Research: sources/linux/drivers/accel/ivpu/ivpu_trace_points.c

## Purpose
`ivpu_trace_points.c` is the tracepoint instantiation unit for the IVPU trace schema.

## Important APIs/data structures
- Defines `CREATE_TRACE_POINTS` before including `ivpu_trace.h`.
- Wraps the inclusion in `#ifndef __CHECKER__`, which keeps static-analysis tooling from instantiating tracepoint definitions.

## Control flow
- There is no runtime control flow. The file exists so the kernel trace macros emit exactly one set of tracepoint definitions at link time.

## Dependencies
- Sole dependency is `ivpu_trace.h`, which carries all event definitions.

## Integration points
- The build system must compile this file once anywhere the IVPU driver wants PM/job/JSM tracepoints to be available.
- All `trace_*` call sites elsewhere in the driver rely on this translation unit to provide the backing symbols.

## Risks
- Removing or duplicating this file would cause missing-symbol or duplicate-definition failures for tracepoints.
- The `__CHECKER__` guard reflects tooling sensitivity; changing it can break sparse/static analysis workflows.

## Test/build signals
- Primary signal is build/link correctness for tracepoint symbols.
- Runtime validation is indirect: if trace events appear in tracing tools, this file was compiled and linked correctly.
