# Research: sources/linux/drivers/infiniband/core/trace.c

## Purpose

`trace.c` instantiates RDMA core tracepoints. It defines `CREATE_TRACE_POINTS` before including the RDMA core trace event header so the tracepoint storage and metadata are emitted exactly once.

## Important APIs/Data Structures

- `CREATE_TRACE_POINTS` switches `<trace/events/rdma_core.h>` from declaration mode to definition mode.
- `<trace/events/rdma_core.h>` contains the actual trace event definitions consumed by the kernel tracing infrastructure.

## Control Flow

There is no runtime control flow in this file. Its effect occurs at build time and link time: including the trace header with `CREATE_TRACE_POINTS` generates tracepoint definitions that other files can reference.

## Dependencies

- Linux tracepoint infrastructure.
- The RDMA trace event header at `<trace/events/rdma_core.h>`.
- Build-system discipline that only one C file defines `CREATE_TRACE_POINTS` for the same trace header.

## Integration Points

Other RDMA core files can call tracepoint helpers declared by the trace event header. Ftrace, perf, and tracefs users consume the generated RDMA core events for observability.

## Risks

- Defining `CREATE_TRACE_POINTS` in more than one compilation unit for the same header would cause duplicate definitions.
- Removing this file or omitting it from the build would leave tracepoint users unresolved or disable RDMA core trace events.
- Actual event field stability is controlled by the included trace header, not this stub.

## Test/Build Signals

- Build/link success is the primary signal because tracepoint definitions must resolve exactly once.
- Runtime signals include RDMA core events appearing under tracefs and being enableable through standard tracing tools.
- Any change should be checked with a kernel build that includes RDMA core tracing.
