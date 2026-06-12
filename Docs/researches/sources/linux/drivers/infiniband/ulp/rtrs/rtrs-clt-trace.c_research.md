# Research: sources/linux/drivers/infiniband/ulp/rtrs/rtrs-clt-trace.c

## Purpose

`rtrs-clt-trace.c` instantiates RTRS client tracepoints declared in `rtrs-clt-trace.h`. It is the translation unit that defines trace event storage and registration code for client connection/reconnect/error-recovery events.

## Important APIs/Data Structures

- Includes `rtrs.h` and `rtrs-clt.h` before trace definitions so tracepoint field assignment can access RTRS client types.
- Defines `CREATE_TRACE_POINTS` before including `rtrs-clt-trace.h`, which converts trace declarations into definitions.
- The actual event classes and events are declared in the header.

## Control Flow

There is no ordinary runtime control flow in this file. Its compile-time role is to instantiate tracepoints. At runtime, generated tracepoint code is called wherever the RTRS client emits the events declared in the header.

## Dependencies

The file depends on the Linux tracepoint framework, the trace header, and RTRS client/core structure definitions. The matching Makefile supplies `-I$(src)` so the trace include path can resolve `rtrs-clt-trace.h`.

## Integration Points

- Integrated into `rtrs-client-y` by `rtrs/Makefile`.
- Provides generated trace symbols for events such as `rtrs_clt_reconnect_work`, `rtrs_clt_close_conns`, and `rtrs_rdma_error_recovery`.
- Enables ftrace/perf/tracefs users to observe RTRS client state transitions and reconnect counters.

## Risks

- `CREATE_TRACE_POINTS` must appear in exactly one translation unit for this trace header; duplicating it elsewhere would cause duplicate definitions.
- Include order matters because the header's `TP_fast_assign` references `struct rtrs_clt_path` and `struct rtrs_clt_sess` fields.
- Trace header path settings depend on the Makefile CFLAGS and can fail if file names or paths change.

## Test/Build Signals

- Build should generate tracepoint code without unresolved type or include errors.
- Runtime validation can enable the `rtrs_clt` trace system and verify that client reconnect, close, and RDMA error-recovery paths emit events with session name, state, attempts, and counters.
- Module load should not report duplicate tracepoint registration symbols.
