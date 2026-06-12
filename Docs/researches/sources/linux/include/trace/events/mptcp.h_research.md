# Research: sources/linux/include/trace/events/mptcp.h

## Purpose
Defines the `mptcp` trace system for multipath TCP send-path, mapping, ACK-window, data-availability, and receive-buffer-growth diagnostics. The header turns internal MPTCP socket, subflow, and extension state into ftrace/perf-visible records.

## Important APIs/Data Structures
`TRACE_EVENT(mptcp_subflow_get_send)`, `DECLARE_EVENT_CLASS(mptcp_dump_mpext)`, `mptcp_sendmsg_frag`, `get_mapping_status`, `ack_update_msk`, `subflow_check_data_avail`, and `mptcp_rcvbuf_grow`. Important data comes from `struct mptcp_subflow_context`, `struct mptcp_ext`, `struct sock`, `struct mptcp_sock`, TCP socket fields, and address fields supplied through `net_probe_common.h` helpers.

## Control Flow
Call sites pass live MPTCP objects into tracepoints; `TP_fast_assign` snapshots booleans, sequence/ACK numbers, pacing, send-window, mapping flags, reset reason, RTT, copied bytes, in-queue data, and receive window state. Printing then formats mapping status symbolically and renders IPv4/IPv6 socket identity through common network probe macros.

## Dependencies
Includes IPv6, TCP, tracepoint, socket diagnostic, reset-reason, and `trace/events/net_probe_common.h`. The receive-buffer trace depends on helpers such as `mptcp_sk()`, `inet_sk()`, `tcp_sk()`, `mptcp_subflow_tcp_sock()`, `sk_fullsock()`, and conditional address handling from the included common header.

## Integration Points
Integrated by MPTCP core call sites that include this header and emit `trace_mptcp_*` probes during subflow selection, sendmsg fragmentation, mapping validation, ACK advancement, receive availability checks, and receive-buffer growth. The generated trace ABI appears under the `mptcp` trace event namespace.

## Risks
Tracepoints dereference nested socket and MPTCP structures, so call sites must pass objects with stable lifetimes and full-socket checks where needed. Printed fields expose connection addresses and ports. Any change to MPTCP extension layout, reset reason semantics, or receive-buffer accounting can silently alter trace meaning.

## Test/Build Signals
Build signals are successful preprocessing of `include/trace/events/mptcp.h` and generation through `trace/define_trace.h`. Runtime signals are readable `mptcp:*` events with nonzero pacing/window/address fields in MPTCP traffic and symbolic mapping status output.
