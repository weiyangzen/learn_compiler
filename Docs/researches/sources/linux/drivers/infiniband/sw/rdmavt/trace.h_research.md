# Research: sources/linux/drivers/infiniband/sw/rdmavt/trace.h

## Purpose
`trace.h` is the umbrella include for all RDMAVT trace event headers. It also defines shared trace entry macros for recording the RDMAVT device name.

## Important APIs/Data Structures
The shared macros are `RDI_DEV_ENTRY(rdi)` and `RDI_DEV_ASSIGN(rdi)`, used by trace events to store a `dev` string. It includes trace event families for misc RDMAVT, QP, TX, MR, CQ, and RC.

## Control Flow
There is no runtime control flow. Preprocessor inclusion order is important: common macros are defined first, then each trace header consumes them while declaring events and setting its own `TRACE_SYSTEM`.

## Dependencies
The macros depend on `rvt_get_ibdev_name(rdi)`. The included trace headers depend on Linux tracepoint infrastructure and RDMA/RDMAVT object definitions.

## Integration Points
`trace.c` includes this file with `CREATE_TRACE_POINTS` to instantiate events. Other source files include individual trace headers or the umbrella indirectly to use `trace_rvt_*` call sites.

## Risks
Because this file centralizes shared trace macros, changing the macro names or fields affects every trace event class. Trace events also assume that device-name string assignment is valid for the passed object.

## Test/Build Signals
Build success validates macro compatibility across all trace headers. Runtime trace availability under each RDMAVT trace system confirms correct inclusion and instantiation.
