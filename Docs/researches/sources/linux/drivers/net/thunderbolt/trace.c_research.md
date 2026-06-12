# Research: sources/linux/drivers/net/thunderbolt/trace.c

## Purpose
`trace.c` instantiates the Thunderbolt/USB4 networking tracepoints declared in `trace.h`. It is intentionally small: defining `CREATE_TRACE_POINTS` before including the local trace header causes the tracepoint storage and registration metadata to be emitted in this translation unit.

## Important APIs/data structures
The only functional elements are `#define CREATE_TRACE_POINTS` and `#include "trace.h"`. The concrete trace events and event classes are declared in `trace.h`, while this file provides their definitions to the linker.

## Control flow
There is no runtime control flow in this file. During compilation, the tracepoint macros expand into definitions because `CREATE_TRACE_POINTS` is set. At runtime, the kernel tracing subsystem uses those definitions when events are enabled.

## Dependencies
This file depends on `trace.h` and the kernel tracepoint infrastructure. The local Makefile adds `-I$(src)` for `trace.o` so the generated trace include path can resolve the local header.

## Integration points
`main.c` includes `trace.h` to call trace events, while `trace.c` provides the single definition site. The object is linked into `thunderbolt_net.o` by the Thunderbolt networking Makefile.

## Risks
If another file also defines `CREATE_TRACE_POINTS` for this header, duplicate tracepoint definitions would occur. If this file is not linked, trace event references from the driver may be missing. The include path must stay aligned with `TRACE_INCLUDE_PATH` in `trace.h`.

## Test/build signals
Build signals are successful compilation of `trace.o`, no duplicate or missing tracepoint symbols, and successful module linkage. Runtime validation is that `thunderbolt_net` events appear under the tracing events hierarchy and can be enabled while exercising RX, TX, allocation, and free paths.
