# Research: sources/linux/drivers/misc/ocxl/trace.c

## Purpose
Instantiates the OCXL tracepoints declared in `trace.h`.

## Important APIs/Data Structures
Defines `CREATE_TRACE_POINTS` before including `trace.h`, guarded out for sparse `__CHECKER__`. It has no local runtime data structures beyond tracepoint generation.

## Control Flow
At build time, including `trace.h` with `CREATE_TRACE_POINTS` emits the tracepoint definitions. Runtime control flow is driven by tracepoint call sites in other OCXL files.

## Dependencies
Depends on the Linux tracepoint infrastructure and the declarations in `trace.h`.

## Integration Points
This file must be linked exactly once into the OCXL module so tracepoint symbols are defined for `link.c` and other OCXL components that call `trace_ocxl_*()`.

## Risks
If omitted from the build, tracepoint call sites will lack definitions. If multiple objects define `CREATE_TRACE_POINTS` for the same header, duplicate symbols can result.

## Test/Build Signals
Build success confirms tracepoint instantiation. Runtime signal is availability of OCXL events under tracing infrastructure when the module is loaded.
