# Research: sources/linux/drivers/infiniband/ulp/rtrs/rtrs-srv-trace.h

## Purpose

This header declares the RTRS server trace system and the `send_io_resp_imm` trace event. It gives developers observability into server IO response posting, especially invalidation and re-registration decisions.

## Important APIs/Data Structures

- `TRACE_SYSTEM rtrs_srv` names the trace event subsystem.
- `TRACE_DEFINE_ENUM()` entries register the symbolic server states `RTRS_SRV_CONNECTING`, `RTRS_SRV_CONNECTED`, `RTRS_SRV_CLOSING`, and `RTRS_SRV_CLOSED`.
- `show_rtrs_srv_state()` maps server state integers to trace-printable symbols.
- `TRACE_EVENT(send_io_resp_imm, ...)` takes `struct rtrs_srv_op *id`, `bool need_inval`, `bool always_invalidate`, and `int errno`.
- Captured fields include direction, invalidation flags, message id, connection WR count, path signal interval, server state, errno, and session name.

## Control Flow

- `send_io_resp_imm()` in `rtrs-srv.c` calls `trace_send_io_resp_imm()` before building the response WR chain.
- The trace event derives `con`, shared `struct rtrs_path`, and `struct rtrs_srv_path` from the operation id.
- Fast assignment snapshots state and counters into the trace buffer; print formatting later renders symbolic direction and state.
- The bottom of the file sets `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE`, then includes `<trace/define_trace.h>`.

## Dependencies

- Includes `<linux/tracepoint.h>`.
- Relies on `struct rtrs_srv_op`, `struct rtrs_srv_con`, `struct rtrs_srv_path`, `struct rtrs_path`, and helper `to_srv_path()` being visible when tracepoints are instantiated.
- Uses `READ`, `WRITE`, `NAME_MAX`, `atomic_read()`, `kobject_name()`, and `memcpy()` from kernel/RTRS context.

## Integration Points

- Instantiated by `rtrs-srv-trace.c`.
- Used by `rtrs-srv.c` to inspect response behavior under success, error, remote invalidation, and `always_invalidate` modes.
- Exposed to ftrace/perf-style kernel tracing as `rtrs_srv:send_io_resp_imm`.

## Risks

- `memcpy()` copies `NAME_MAX` bytes from `kobject_name(&srv_path->kobj)` without length calculation; this assumes the kobject name storage is valid and sufficiently accessible for the tracepoint lifetime.
- Trace field layout is part of tracing ABI expectations for tools; changing fields or print formats can break scripts.
- Tracepoints must avoid side effects. This event only snapshots values, which is appropriate.

## Test/Build Signals

- Build signal: trace macros expand cleanly when included from `rtrs-srv-trace.c`.
- Runtime signal: enabling the event captures server IO response attempts with correct symbolic state and direction.
- Debug signal: traces can distinguish `need_inval` from global `always_invalidate`, which is useful when diagnosing rkey churn or missing invalidations.
