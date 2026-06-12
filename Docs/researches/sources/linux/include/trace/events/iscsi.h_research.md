# Research: sources/linux/include/trace/events/iscsi.h

## Purpose
`iscsi.h` defines iSCSI debug tracepoints as categorized dynamic log message events.

## Important APIs/data structures
- `TRACE_SYSTEM` is `iscsi`.
- Trace events: `iscsi_dbg_conn`, `iscsi_dbg_session`, `iscsi_dbg_eh`, `iscsi_dbg_tcp`, `iscsi_dbg_sw_tcp`, `iscsi_dbg_trans_session`, `iscsi_dbg_trans_conn`
- Event classes/templates: `iscsi_log_msg`
- `iscsi_log_msg` class records device name and formatted message text; derived events cover connection, session, error handler, TCP, software TCP, and transport session/connection logs.

## Control flow
iSCSI code emits category-specific debug events instead of or alongside textual debug logging.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; call sites supply device and formatted message strings.

## Integration points
Connects iSCSI transport/session/connection diagnostics to ftrace without enabling broad printk logging.

## Risks
Free-form messages are less stable for automated parsing; formatting cost and message volume depend on debug paths.

## Test/build signals
Build validates iSCSI tracepoint call sites; runtime signal is `events/iscsi/*` while enabling targeted iSCSI debug traces.
