# Research: sources/linux/net/sched/sch_skbprio.c

## Purpose

`sch_skbprio.c` implements the `skbprio` qdisc, a priority queue that orders packets by `skb->priority`. Under congestion it favors higher-priority packets by dropping already-enqueued lower-priority packets to make room.

## Important APIs/Data Structures

- `struct skbprio_sched_data` contains one `sk_buff_head` and one `gnet_stats_queue` per priority, plus cached `highest_prio` and `lowest_prio`.
- `calc_new_high_prio()` and `calc_new_low_prio()` rescan non-empty priority queues after a boundary queue becomes empty.
- `skbprio_enqueue()` clamps `skb->priority` to `SKBPRIO_MAX_PRIORITY - 1`, enqueues if below `sch->limit`, or performs congestion replacement/drop logic.
- `skbprio_dequeue()` removes from the highest non-empty priority queue and updates qdisc/class stats.
- `skbprio_change()`, `skbprio_init()`, `skbprio_dump()`, `skbprio_reset()`, and `skbprio_destroy()` handle netlink options and lifecycle.
- `skbprio_class_ops` and `skbprio_qdisc_ops` expose class stats and register the `"skbprio"` qdisc.

## Control Flow

Initialization creates all per-priority skb queues, clears per-priority queue stats, sets default boundaries to empty-state values, and defaults `sch->limit` to 64 unless options override it.

On enqueue, the qdisc appends the packet to its priority queue while total qdisc length is below `sch->limit`. If the qdisc is full and the incoming priority is not higher than the current lowest queued priority, the incoming skb is dropped and that priority's drop/overlimit counters are incremented. If the incoming skb is higher priority, it is admitted, the tail packet from the current lowest-priority queue is dropped, and the lowest/highest caches are recalculated as needed. Successful replacement returns congestion notification.

On dequeue, the qdisc removes the head skb from the current highest-priority queue, decrements qdisc backlog and length, updates byte/packet stats, and recalculates `highest_prio` if the queue became empty. Reset/destroy purge every per-priority queue.

## Dependencies

This file uses Linux qdisc infrastructure, skb queue primitives, `tc_skbprio_qopt`, `SKBPRIO_MAX_PRIORITY`, qdisc backlog/stat helpers, netlink option encoding, and module registration helpers.

## Integration Points

The module registers `skbprio_qdisc_ops` under id `"skbprio"` and autoload alias `net-sch-skbprio`. Per-priority classes are exposed as class ids `1..SKBPRIO_MAX_PRIORITY` for stats walks and dumps. Users configure the queue limit through the `TCA_OPTIONS` payload containing `struct tc_skbprio_qopt`.

## Risks

The priority convention is inverted relative to some user expectations: higher numeric `skb->priority` is served first. Priority cache correctness is critical because enqueue replacement and dequeue both rely on `highest_prio`/`lowest_prio`. The qdisc drops from the tail of the lowest-priority queue, so FIFO ordering is preserved within admitted priority bands except under replacement. `skbprio_dump_class_stats()` indexes `qstats[cl - 1]`; callers must provide class ids in the expected range.

## Test/Build Signals

Build signals are successful compilation with packet scheduler support and the `tc_skbprio_qopt` ABI available. Runtime signals include `tc qdisc add ... skbprio`, correct netlink dump of `limit`, dequeue preference for highest numeric priority, incoming low-priority drops when full, replacement of lowest-priority queued packets by higher-priority arrivals, and per-class queue stats reflecting backlog/drop/overlimit changes.
