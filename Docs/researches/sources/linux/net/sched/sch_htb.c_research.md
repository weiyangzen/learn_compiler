# Research: sources/linux/net/sched/sch_htb.c

## Purpose

`sch_htb.c` implements the Hierarchical Token Bucket qdisc. It provides classful bandwidth shaping with a tree of classes, per-class rate and ceil token buckets, priority-aware borrowing, direct unshaped traffic, and optional hardware offload through `TC_SETUP_QDISC_HTB`.

## Important APIs/Data Structures

- `struct htb_sched` is the qdisc-private root state: class hash, root filters, direct queue, watchdog/work item, per-level event queues, active row masks, and offload direct qdiscs.
- `struct htb_class` represents both inner and leaf classes. It stores rate/ceil configs, token state, parent/children links, per-class filters, estimators, stats, and either a leaf qdisc or inner priority feed trees.
- `enum htb_cmode` tracks whether a class can send, may borrow, or cannot send.
- `struct htb_prio` and `struct htb_level` organize active classes in red-black trees by priority and hierarchy level.
- Main qdisc/class callbacks are `htb_enqueue()`, `htb_dequeue()`, `htb_init()`, `htb_attach()`, `htb_reset()`, `htb_destroy()`, `htb_change_class()`, `htb_delete()`, `htb_graft()`, `htb_tcf_block()`, and stats/dump helpers.

## Control Flow

Initialization parses `TCA_HTB_INIT`, validates the protocol version, sets `rate2quantum`, default class, and direct queue length, initializes the class hash, watchdog, work item, and optional offload state. In offload mode it creates per-TX-queue direct qdiscs and sends `TC_HTB_CREATE` to the driver.

Enqueue classifies packets using `skb->priority`, qdisc filters, inner class filters, and the configured default class. Packets targeting `major:0` or with no usable class enter the direct queue; packets targeting leaves are enqueued to the leaf qdisc and activate the leaf in HTB's feed structures.

Dequeue first drains the direct queue. Otherwise it updates cached time, processes token-bucket events per level with `htb_do_events()`, scans active rows by priority, chooses a leaf through feed trees, dequeues from the child qdisc, charges the leaf and ancestors through token and ceil buckets, and schedules the watchdog or work item for the next event.

Class changes create or modify `struct htb_class`, establish per-class filters and estimators, precompute rates, assign leaf qdiscs, convert a leaf parent into an inner node when adding a child, compute quantum, and update the class hash. Deletion rejects classes with children or external references, purges leaf qdiscs, removes feed/event state, and may convert a last-child parent back to a leaf.

## Dependencies

- Core qdisc, class hash, watchdog, netlink, rtnetlink, skb, red-black tree, workqueue, and estimator APIs.
- Traffic-control filters and actions through `tcf_block_get()`, `tcf_classify()`, `bind_tcf`, and `unbind_tcf`.
- Rate calculation helpers such as `psched_ratecfg_precompute()`, `psched_l2t_ns()`, and `PSCHED_TICKS2NS()`.
- Optional hardware offload through `tc_can_offload()` and device `ndo_setup_tc(TC_SETUP_QDISC_HTB, ...)`.

## Integration Points

- Registers `htb_qdisc_ops` under qdisc id `htb`.
- Exposes class operations for filter binding, class creation/deletion, qdisc grafting, queue selection, walking, dumping, and statistics.
- Integrates with drivers via `TC_HTB_CREATE`, `TC_HTB_DESTROY`, `TC_HTB_LEAF_ALLOC_QUEUE`, `TC_HTB_LEAF_TO_INNER`, `TC_HTB_NODE_MODIFY`, and leaf delete/query commands.
- Uses a qdisc watchdog for future token availability and a work item to reschedule when event processing exceeds the bounded scan window.

## Risks

- The shaping logic is sensitive to red-black tree membership, `prio_activity`, and `pq_node` state; stale nodes can corrupt active scheduling.
- Offload mode has complex qdisc ownership and queue grafting rules, with extra reference counts for qdiscs attached both to classes and device queues.
- Parent-to-leaf and leaf-to-inner transitions must keep child counts, class levels, filter references, and stats bias coherent.
- The listed snapshot contains duplicated code fragments such as a duplicated `else`, duplicated `return ret`, and repeated `return 0`; these are build risks in this corpus copy.
- Time and token arithmetic uses signed nanosecond counters; incorrect buffer or quantum values can cause stalls, overlimits, or unfair borrowing.

## Test/Build Signals

- Build should compile `sch_htb.c` with `CONFIG_NET_SCHED` and catch the duplicated syntax in this snapshot if it remains present.
- Runtime smoke tests are `tc qdisc add ... htb`, adding root and child classes with rates/ceils, enqueueing traffic, and checking class stats, overlimits, borrows, lends, and watchdog wakeups.
- Filter integration can be tested with fw/u32/flower classifiers targeting leaf and inner classes.
- Offload paths need a driver supporting `TC_SETUP_QDISC_HTB`; failure paths should emit extack messages rather than leaking qdiscs.
