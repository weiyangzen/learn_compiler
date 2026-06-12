# Research: sources/linux/include/trace/events/handshake.h

## Purpose
`handshake.h` defines tracepoints for the kernel handshake service and TLS record/alert observation.

## Important APIs/data structures
- `TRACE_SYSTEM` is `handshake`.
- Trace events: `handshake_complete`, `tls_contenttype`, `handshake_submit`, `handshake_submit_err`, `handshake_cancel`, `handshake_cancel_none`, `handshake_cancel_busy`, `handshake_destruct`, `handshake_notify_err`, `handshake_cmd_accept`, `handshake_cmd_accept_err`, `handshake_cmd_done`, `handshake_cmd_done_err`, `tls_alert_send`, `tls_alert_recv`
- Event classes/templates: `handshake_event_class`, `handshake_fd_class`, `handshake_error_class`, `handshake_alert_class`
- Event classes represent request lifetime, fd-based netlink commands, errors, and TLS alerts; helper tables map TLS content types, alert levels, and alert descriptions to strings.

## Control flow
Handshake code emits submit/cancel/destruct/complete events, netlink accept/done/error events, and TLS content/alert events populated from sockets and network namespace ids.

## Dependencies
- Direct includes: `linux/net.h`, `net/tls_prot.h`, `linux/tracepoint.h`, `trace/events/net_probe_common.h`, `trace/define_trace.h`
- Includes `linux/net.h`, `net/tls_prot.h`, `linux/tracepoint.h`, and `trace/events/net_probe_common.h` for address/port storage helpers.

## Integration points
Connects socket/TLS handshake infrastructure and netlink control paths to ftrace/perf diagnostics.

## Risks
Tracepoint payloads include socket pointers and peer addresses; request pointer lifetime matters because traces snapshot addresses, not object contents.

## Test/build signals
Build validates TLS enum availability and trace prototypes; runtime signal is `events/handshake/*` while using kernel-managed handshakes or TLS alerts.
