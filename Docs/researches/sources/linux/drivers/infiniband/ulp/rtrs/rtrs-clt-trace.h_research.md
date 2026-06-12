# Research: sources/linux/drivers/infiniband/ulp/rtrs/rtrs-clt-trace.h

## Purpose

`rtrs-clt-trace.h` declares RTRS client trace events for connection state transitions and recovery activity. It defines symbolic client state names and a reusable event class that records path/session reconnect context for tracing.

## Important APIs/Data Structures

- `TRACE_SYSTEM rtrs_clt` names the trace subsystem.
- Forward declarations cover `struct rtrs_clt_path` and `struct rtrs_clt_sess`.
- `TRACE_DEFINE_ENUM()` registers symbolic values for RTRS client states from connecting through dead.
- `show_rtrs_clt_state()` maps state constants to printable names.
- `DECLARE_EVENT_CLASS(rtrs_clt_conn_class, ...)` captures state, reconnect attempts, max attempts, failure count, success count, and session/path kobject name.
- `DEFINE_CLT_CONN_EVENT()` creates concrete events: `rtrs_clt_reconnect_work`, `rtrs_clt_close_conns`, and `rtrs_rdma_error_recovery`.

## Control Flow

When a tracepoint using this class fires, the generated fast-assign code reads the client session from `clt_path->clt`, copies state and reconnect counters, fetches stats counters, and copies the kobject name into a fixed-size trace entry. The print format then renders the session name, symbolic state, attempts, max attempts, failures, and successes.

## Dependencies

The header depends on Linux tracepoint macros and on RTRS client state constants and structure layouts being available in the translation unit that instantiates it. It ends with `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE rtrs-clt-trace`, which relies on local include path support from the Makefile.

## Integration Points

- Instantiated by `rtrs-clt-trace.c` with `CREATE_TRACE_POINTS`.
- Included by RTRS client implementation files that need to emit trace events.
- Exposes events to kernel tracing tools under the `rtrs_clt` trace system.

## Risks

- `TP_fast_assign` directly dereferences `clt_path->stats` and `clt_path->kobj`; callers must only trace paths with initialized stats and kobjects.
- Copying `kobject_name()` into `NAME_MAX` assumes a non-null, bounded session/path name.
- State enums must stay synchronized with the client state enum; missing new states would display as raw/unknown symbols.
- Trace include metadata must match the file basename; renaming requires updating `TRACE_INCLUDE_FILE`.

## Test/Build Signals

- Build validates trace macro expansion, state constant visibility, and field offsets for `rtrs_clt_path`, `rtrs_clt_sess`, and stats.
- Runtime checks can enable each declared event and verify output includes symbolic state and reconnect counters.
- Adding new RTRS client states should be accompanied by trace enum and print mapping updates.
