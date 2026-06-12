# Research: sources/linux/include/trace/events/qdisc.h

## Purpose
Defines the `qdisc` trace system for queueing discipline enqueue, dequeue, drop, reset, destroy, and create paths.

## Important APIs/Data Structures
`qdisc_dequeue`, `qdisc_enqueue`, `qdisc_drop`, `qdisc_reset`, `qdisc_destroy`, and `qdisc_create` record `struct Qdisc *`, `struct sk_buff *`, device names, handles, parent identifiers, packet lengths, and return/error data.

## Control Flow
Traffic-control code emits events as packets enter/leave/drop from qdiscs and as qdisc instances are created, reset, or destroyed. Trace assignments snapshot qdisc identity and skb metadata at each lifecycle point.

## Dependencies
Includes `linux/skbuff.h`, `linux/netdevice.h`, `linux/tracepoint.h`, `linux/ftrace.h`, `linux/pkt_sched.h`, and `net/sch_generic.h`.

## Integration Points
Traffic shaping and scheduling diagnostics consume these events to correlate qdisc configuration with packet behavior under the `qdisc` namespace.

## Risks
Packet metadata and device names may be sensitive. Enqueue/dequeue can be very high frequency. Qdisc and skb pointers must be valid at trace time and should be treated as transient identifiers.

## Test/Build Signals
Build validates qdisc and skb field access. Runtime signals are enqueue/dequeue/drop traces during traffic through configured qdiscs.
