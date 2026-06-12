# Research: sources/linux/include/trace/events/tcp.h

## Purpose
Defines tracepoints for TCP socket, packet, congestion-control, hash-table, retransmit, reset, and TCP-AO activity. The trace system is `tcp`, so generated events appear under the kernel tracing namespace for that system when this header is included through the trace-event generation pipeline.

## Important APIs/Data Structures
The main API surface is the tracepoint macro set: `DEFINE_EVENT` (17), `TRACE_EVENT` (7), `DECLARE_EVENT_CLASS` (6). Event or class names found in the file include `tcp_retransmit_skb`, `tcp_send_reset`, `tcp_event_sk`, `tcp_rcvbuf_grow`, `tcp_retransmit_synack`, `tcp_sendmsg_locked`, `tcp_probe`, `tcp_event_skb`, `tcp_cong_state_set`, `tcp_hash_event`, `tcp_ao_event`, `tcp_ao_event_sk`, `tcp_ao_event_sne`. Referenced kernel data structures include `sock`, `sk_buff`, `inet_sock`, `sockaddr_in6`, `tcphdr`, `tcp_sock`, `request_sock`, `inet_request_sock`, `msghdr`, and representative trace entry field types include `const void *`, `int`, `__u16`, `__u8`, `enum sk_rst_reason`, `__u64`, `__u32`, `bool`.

Substantive local helper macros/constants:
- `FN(reason)` = `TRACE_DEFINE_ENUM(SK_RST_REASON_##reason);`
- `FN(reason)` = `{ SK_RST_REASON_##reason, #reason },`
- `FNe(reason)` = `{ SK_RST_REASON_##reason, #reason }`

## Control Flow
This header has no standalone runtime control flow. At compile time, `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT` declarations are repeatedly reinterpreted by the trace stages to build raw event structs, offset helpers, print functions, field metadata, callbacks, and registration objects. At runtime, subsystem instrumentation calls the generated `trace_{event}` helpers; enabled events reserve a trace buffer entry, run `TP_fast_assign`, and format fields with `TP_printk` for tracefs, perf, or BPF consumers.

## Dependencies
Direct includes are `<linux/ipv6.h>`, `<linux/tcp.h>`, `<linux/tracepoint.h>`, `<net/ipv6.h>`, `<net/tcp.h>`, `<linux/sock_diag.h>`, `<net/rstreason.h>`, `<trace/events/net_probe_common.h>`, `<trace/define_trace.h>`. The trailing `trace/define_trace.h` include, when present, is the integration trigger that causes this declarative header to instantiate tracepoint objects in exactly one translation unit. Semantic dependencies are the subsystem structures passed through `TP_PROTO`, plus the generic trace-event macro stages under `include/trace/stages`.

## Integration Points
The generated events are consumed by ftrace/tracefs (`events/tcp/...`), perf tracepoint events, eBPF tracepoint programs, and subsystem-specific debugging workflows. Kernel call sites in the associated subsystem depend on the generated prototypes matching `TP_PROTO` and `TP_ARGS`; user-space tooling depends on the emitted format fields and print strings remaining interpretable.

## Risks
Trace event field layout and names are observable ABI-like interfaces for tracing tools, even when the C header itself is internal. Pointer fields, socket or memory-management object lifetimes, enum-to-string helper macros, and conditional event variants can cause misleading traces if arguments are stale or if format strings diverge from assigned fields. Include order is also delicate because trace headers are intentionally included multiple times with different macro definitions.

## Test/Build Signals
Useful signals are successful compilation of kernel objects that include this header, `trace_events` generation without macro-expansion warnings, and boot/runtime checks that the expected `tcp` events appear under tracefs. Focused runtime validation can enable representative events from this header and verify that recorded fields match subsystem activity without TP_printk format errors.
