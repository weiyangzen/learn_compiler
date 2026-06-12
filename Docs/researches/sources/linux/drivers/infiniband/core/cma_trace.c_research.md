# Research: sources/linux/drivers/infiniband/core/cma_trace.c

## Purpose

`cma_trace.c` instantiates the RDMA CMA tracepoints declared in `cma_trace.h`. It is the single translation unit that defines `CREATE_TRACE_POINTS` for the RDMA CM trace system.

## Important APIs/Data Structures

- `CREATE_TRACE_POINTS` switches `cma_trace.h` from tracepoint declaration mode to definition mode.
- Includes `rdma/rdma_cm.h`, `rdma/ib_cm.h`, and `cma_priv.h` so tracepoint payloads can access `rdma_cm_event`, IB CM event enums, and `rdma_id_private`.
- The file itself defines no functions or data structures beyond generated tracepoint artifacts.

## Control Flow

At build time, the trace infrastructure expands the macros in `cma_trace.h` into tracepoint definitions. Runtime callers in `cma.c` invoke generated functions such as `trace_cm_send_req`, `trace_cm_event_handler`, and `trace_cm_add_one`; this file provides the backing tracepoint objects linked into the module.

## Dependencies

- Linux tracepoint generation through `<trace/define_trace.h>` included by `cma_trace.h`.
- RDMA CM and IB CM type definitions needed by the tracepoint prototypes.
- `cma_priv.h` for private CMA state fields referenced by trace payload assignments.

## Integration Points

- Must be compiled exactly once with `CREATE_TRACE_POINTS`; other users include `cma_trace.h` without that define.
- Links with `cma.c`, which emits every CMA tracepoint.
- Trace output becomes available through the kernel tracing subsystem under the `rdma_cma` trace system.

## Risks

- Moving `CREATE_TRACE_POINTS` to another file or including `cma_trace.h` with it in multiple units would cause duplicate tracepoint definitions.
- Tracepoint prototypes are coupled to private CMA and RDMA CM structures; field changes in `cma_priv.h` or public RDMA headers can break generation.
- Missing includes here may not appear when only declaration-mode includes are tested.

## Test/Build Signals

- Successful module build confirms tracepoint macro expansion and symbol generation.
- Enabling RDMA CMA trace events at runtime should show events emitted by `cma.c`.
- Build failures around `TRACE_INCLUDE_PATH`, trace event prototypes, or incomplete types point to this file/header pair.
