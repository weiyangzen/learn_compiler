# Research: sources/linux/net/sched/sch_tbf.c

## Purpose

`sch_tbf.c` implements the Token Bucket Filter qdisc. It shapes traffic to a configured sustained rate and optional peak rate, using token accounting and a watchdog timer over an inner child qdisc.

## Important APIs/Data Structures

- `struct tbf_sched_data` stores byte backlog limit, maximum packet size, token bucket depth, optional peak bucket MTU, rate/peak `psched_ratecfg`, current token counts, last time checkpoint, child qdisc, and watchdog.
- `psched_ns_t2l()` converts elapsed nanoseconds into sendable bytes for configured link-layer/rate semantics.
- `tbf_enqueue()` validates packet size, segments eligible GSO packets with `tbf_segment()`, and enqueues into the child qdisc.
- `tbf_dequeue()` peeks at the child, updates sustained and peak token buckets, dequeues if enough tokens exist, or arms the watchdog for the next eligible time.
- `tbf_change()`, `tbf_init()`, `tbf_destroy()`, `tbf_dump()`, and class callbacks manage configuration, child qdisc grafting, and netlink reporting.
- `tbf_offload_change()`, `tbf_offload_destroy()`, `tbf_offload_dump()`, and `tbf_offload_graft()` integrate qdisc offload with capable devices.

## Control Flow

Initialization creates the watchdog, starts with `noop_qdisc`, requires netlink options, records the current time, and calls `tbf_change()`.

Configuration parses `TCA_TBF_*` attributes, obtains legacy rate tables when needed, computes rate and optional peak rate configs, derives bucket durations from burst attributes or legacy tick values, rejects zero `max_size` and peak rates not greater than sustained rates, creates or updates the default `bfifo` child according to `limit`, commits the parameters under the scheduler tree lock, resets token counts to full buckets, and notifies hardware offload.

Enqueue drops packets larger than `max_size` unless they are GSO packets that can be segmented into valid chunks. Accepted packets are enqueued into the child qdisc and reflected in root backlog/length. Dequeue only considers the child head packet to preserve ordering. It computes elapsed tokens since `t_c`, clamps to bucket capacity, subtracts the packet's transmit time from sustained and peak buckets, and sends the packet if both buckets remain non-negative. Otherwise, it schedules the watchdog for the deficit time and reports overlimit.

The class API exposes the single child qdisc as class `1`, allowing graft/leaf/walk/dump operations. Destroy cancels the watchdog, disables offload, and drops the child reference.

## Dependencies

The file depends on packet scheduler rate configuration, qdisc watchdogs, child qdisc APIs, `bfifo_qdisc_ops`, skb GSO segmentation, netlink nested policies, qdisc stats/backlog accounting, and optional device offload through `TC_SETUP_QDISC_TBF`.

## Integration Points

The qdisc registers as `"tbf"` and autoloads through `MODULE_ALIAS_NET_SCH("tbf")`. Users configure it via `tc_tbf_qopt` plus optional 64-bit rate/burst attributes. Drivers can offload replacement, graft, destroy, and stats through `ndo_setup_tc`. The inner qdisc can be replaced by tc class grafting.

## Risks

The token math must avoid underflow and preserve ordering by refusing to search for smaller later packets. Peak-rate validation is required because peak rate less than or equal to sustained rate makes the dual-bucket model invalid. GSO segmentation changes backlog and qlen by more than one packet and must keep qdisc tree accounting exact. The legacy `limit` applies to the default fifo child and no longer bounds backlog after grafting a different child qdisc.

## Test/Build Signals

Build signals are successful compilation with scheduler, GSO, netlink, and offload structures. Runtime signals include `tc qdisc add ... tbf` requiring options, dump output preserving rate/peak/limit values, watchdog wakeups after overlimit, packet pacing matching configured rate, drops or segmentation for oversized packets, single-child class grafting working, and driver offload callbacks when supported.
