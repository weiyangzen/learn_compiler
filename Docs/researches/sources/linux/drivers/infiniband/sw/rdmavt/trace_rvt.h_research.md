# Research: sources/linux/drivers/infiniband/sw/rdmavt/trace_rvt.h

## Purpose
`trace_rvt.h` declares the generic RDMAVT debug tracepoint used for broad device-level messages.

## Important APIs/Data Structures
It defines the `rvt_dbg` trace event under `TRACE_SYSTEM rvt`. The event records a device name from `struct rvt_dev_info` and a string message.

## Control Flow
The file is declarative. Runtime code calls generated `trace_rvt_dbg(rdi, msg)` to publish a message through ftrace instead of normal logging.

## Dependencies
It depends on Linux tracepoint headers, RDMA verbs, `<rdma/rdma_vt.h>`, and shared `RDI_DEV_ENTRY`/`RDI_DEV_ASSIGN` macros.

## Integration Points
`vt.c` uses this event during driver registration and unregistration. It is included by `trace.h` and instantiated by `trace.c`.

## Risks
Trace messages are string-based and less structured than the other event families. Callers must pass stable message pointers for trace assignment. The end comment names `__RVT_TRACE_MISC_H`, which is inconsistent with the guard but not functionally harmful.

## Test/Build Signals
Build success confirms trace declaration correctness. Runtime driver registration/unregistration should produce `rvt:rvt_dbg` events when tracing is enabled.
