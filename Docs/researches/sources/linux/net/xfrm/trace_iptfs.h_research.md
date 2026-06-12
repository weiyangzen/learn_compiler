# Research: sources/linux/net/xfrm/trace_iptfs.h

## Purpose
`trace_iptfs.h` declares tracepoints for IP-TFS receive, reorder/reassembly, transmit queueing, aggregation, fragmentation, and timer behavior. It is included by `xfrm_iptfs.c` when tracepoints are created.

## Important APIs/data structures
- `TRACE_EVENT(iptfs_egress_recv)` records incoming AGGFRAG skb layout and block offset.
- `DECLARE_EVENT_CLASS(iptfs_ingress_preq_event)` backs `iptfs_enqueue`, `iptfs_no_queue_space`, and `iptfs_too_big`.
- `DECLARE_EVENT_CLASS(iptfs_ingress_postq_event)` backs first-dequeue and first-fragment trace events.
- `TRACE_EVENT(iptfs_ingress_nth_peek)` and `TRACE_EVENT(iptfs_ingress_nth_add)` record aggregation of later packets.
- `DECLARE_EVENT_CLASS(iptfs_timer_event)` backs timer start and expiry tracepoints.

## Control flow
The header declares event schemas and print formats. When `CREATE_TRACE_POINTS` is defined in `xfrm_iptfs.c`, the declarations instantiate tracepoint code through `<trace/define_trace.h>`. Runtime IP-TFS code calls these tracepoints around queue admission, dequeue, fragmentation, aggregation, input processing, and timers.

## Dependencies
It depends on tracepoint infrastructure, skbuff structures, IP header helpers, and helper functions declared in `xfrm_iptfs.c` under tracepoint-enabled builds. It forward-declares `struct xfrm_iptfs_data` and relies on the include path override at the end of the file.

## Integration points
The integration point is `xfrm_iptfs.c`, which includes this header and emits the trace events. Kernel tracing tools can subscribe to the `iptfs` trace system to observe IP-TFS behavior without changing packet processing.

## Risks
Trace fields dereference skb internals and IP-TFS state, so layout assumptions must match the call sites. The include path and filename macros must remain outside the include guard for trace generation. Helper functions used in trace assignment must be available in the compilation unit that creates tracepoints.

## Test/build signals
Build signals include successful compilation of `xfrm_iptfs.o` with tracing enabled. Runtime signals include visible events under the `iptfs` trace system when packets are enqueued, fragmented, aggregated, received, or timer-driven.
