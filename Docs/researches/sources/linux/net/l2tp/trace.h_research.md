# Research: sources/linux/net/l2tp/trace.h

## Purpose
This header defines L2TP tracepoints for tunnel/session lifetime events, sequence-number changes, and receive-window packet discards. It provides structured observability for the L2TP core without embedding ad hoc logging in each call site.

## Important APIs/data structures
The file declares trace event classes `tunnel_only_evt`, `session_only_evt`, `session_seqnum_evt`, and `session_pkt_discard_evt`. Concrete events include `register_tunnel`, `delete_tunnel`, `free_tunnel`, `register_session`, `delete_session`, `free_session`, `session_seqnum_lns_enable`, `session_seqnum_lns_disable`, `session_seqnum_update`, `session_seqnum_reset`, `session_pkt_expired`, `session_pkt_outside_rx_window`, and `session_pkt_oos`. Symbol printers map `enum l2tp_encap_type` and `enum l2tp_pwtype` to readable names.

## Control flow
L2TP code calls these tracepoints at tunnel/session registration, deletion, free, sequence update/reset, and discard sites. Each event copies stable fields such as names, IDs, pseudowire type, sequence numbers, or reorder queue length into the trace entry during `TP_fast_assign`, then formats them through `TP_printk`. `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `trace/define_trace.h` generate the tracepoint definitions when included from the trace implementation unit.

## Dependencies
The header depends on the Linux tracepoint framework, public L2TP definitions from `<linux/l2tp.h>`, and internal `struct l2tp_tunnel` and `struct l2tp_session` fields from `l2tp_core.h`. It also relies on skb queue length helpers for reorder queue reporting.

## Integration points
The trace events integrate with ftrace/perf/bpf tracing consumers and any L2TP source files that include this header. Event names are under `TRACE_SYSTEM l2tp`, so users can enable them through the kernel tracing filesystem using the L2TP trace subsystem.

## Risks
Tracepoint field copies assume tunnel and session names are valid fixed-size arrays. The `register_session` format prints `sid` and `psid` in the positions labeled `tid` and `ptid`, which is a diagnostic accuracy risk if not intentional. Tracepoint ABI changes can affect external tooling that filters on event names or fields.

## Test/build signals
Build signals include successful trace header generation and no duplicate `TRACE_SYSTEM` conflicts. Runtime validation should enable L2TP trace events, create and delete tunnels/sessions, exercise sequence updates and reorder discards, and confirm event fields match the corresponding L2TP objects.
