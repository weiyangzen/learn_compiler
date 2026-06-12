# Research: sources/linux/drivers/infiniband/core/cm_trace.c

## Purpose

`cm_trace.c` instantiates the tracepoints declared in `cm_trace.h` for the InfiniBand Connection Manager. It exists as the single translation unit that defines `CREATE_TRACE_POINTS` before including the tracepoint header.

## Important APIs and Data Structures

- `CREATE_TRACE_POINTS` triggers tracepoint definition generation from `cm_trace.h`.
- The file includes `<rdma/rdma_cm.h>` and `"cma_priv.h"` before `"cm_trace.h"` so tracepoint helpers have RDMA CM and CMA context available.
- It does not define functions or data structures directly; its main artifact is compiled tracepoint metadata and callsites declared in the header.

## Control Flow

There is no runtime control flow specific to this file. During compilation, the tracepoint header is included with `CREATE_TRACE_POINTS` set, causing the trace infrastructure to emit definitions. Runtime flow is driven by `trace_icm_*()` calls in `cm.c`, which bind to the generated tracepoints.

## Dependencies

- Linux tracepoint infrastructure through `cm_trace.h`.
- RDMA CM declarations from `<rdma/rdma_cm.h>`.
- Local CMA internals from `cma_priv.h`.
- `cm_trace.h`, which supplies all event class and event declarations.

## Integration Points

- Provides the definitions required by `cm.c` tracepoint callsites such as `trace_icm_send_req()`, `trace_icm_send_rej()`, and `trace_icm_mad_send_err()`.
- Integrates with ftrace/perf/eBPF tracepoint consumers through the generated `ib_cma` trace system.
- Must remain the only compilation unit that defines `CREATE_TRACE_POINTS` for these events to avoid duplicate definitions.

## Risks

- Include ordering matters for tracepoint generation; missing RDMA/CMA declarations can break macro expansion.
- Defining `CREATE_TRACE_POINTS` in multiple files for the same trace header would cause duplicate symbol problems.
- Despite the trace system name being `ib_cma`, most callsites in this subset are in IB CM code, so renaming or moving files requires preserving trace ABI expectations.

## Test and Build Signals

- Build success confirms tracepoint definitions are emitted exactly once.
- Runtime trace validation can enable `ib_cma:*` events and confirm CM activity produces records.
- Linker errors for duplicate or missing tracepoint symbols would indicate incorrect tracepoint instantiation.
