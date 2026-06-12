# Research: sources/linux/net/sched/sch_ets.c

## Purpose
`sch_ets.c` implements the `ets` qdisc, a classful Enhanced Transmission Selection scheduler. It combines strict-priority bands with bandwidth-sharing DRR-like bands to model IEEE 802.1Qaz transmission selection. Unlike fully dynamic classful qdiscs, ETS class count, strict-band count, quanta, and priority map are configured through qdisc options; individual class add/remove is intentionally unsupported.

## Important APIs/Data Structures
`struct ets_sched` is the qdisc private state. It owns the active DRR list, optional classifier block, band counts, `prio2band`, and fixed `classes[TCQ_ETS_MAX_BANDS]`.

`struct ets_class` stores a child qdisc, DRR quantum/deficit, active-list node, and stats placeholders. Strict classes are identified by index `< nstrict`; non-strict classes use `alist`, `quantum`, and `deficit`.

The main qdisc API surface is `ets_qdisc_ops`: `.enqueue`, `.dequeue`, `.peek`, `.change`, `.init`, `.reset`, `.destroy`, and `.dump`. Class operations are exposed through `ets_class_ops`: class change, graft, leaf, find, qlen notification, stats dumping, walk, and classifier binding.

Netlink parsing is driven by `ets_policy`, `ets_priomap_policy`, `ets_quanta_policy`, and `ets_class_policy`. Hardware offload integration uses `tc_ets_qopt_offload` with `TC_SETUP_QDISC_ETS`.

## Control Flow
Initialization requires options, obtains a classifier block via `tcf_block_get`, initializes active-list nodes, then delegates to `ets_qdisc_change`.

Configuration parses `TCA_ETS_NBANDS`, optional `TCA_ETS_NSTRICT`, `TCA_ETS_PRIOMAP`, and `TCA_ETS_QUANTA`. Missing quanta for non-strict bands default to device MTU. Before committing an increased band count, it preallocates new default `pfifo` child qdiscs. Under `sch_tree_lock`, it purges removed bands, updates strict/non-strict active state, commits counts/map/quanta, and installs new child qdiscs.

Enqueue classifies a packet using a direct major handle, optional filter chain, or `prio2band`. The packet is enqueued into the selected child qdisc. A newly non-empty non-strict class is appended to the active DRR list with its deficit reset to quantum, while the parent qdisc backlog and qlen are incremented.

Dequeue first scans strict bands in increasing order and returns the first packet available. If strict bands are empty, it uses the active non-strict list: peek the head class, send when packet length fits the deficit, otherwise add quantum and rotate the class to the tail. Empty child qdiscs are removed from the active list.

## Dependencies
This file depends on core qdisc APIs from `net/sch_generic.h` and `net/pkt_sched.h`, classifier APIs from `net/pkt_cls.h`, netlink helpers, `pfifo_qdisc_ops`, `noop_qdisc`, and qdisc offload helpers. It also depends on kernel list management and gen stats structures.

## Integration Points
The scheduler registers with `register_qdisc` under id `ets` and module alias `net-sch-ets`. It integrates with `tc` via `TCA_ETS_*` attributes and exposes child classes as minor ids `1..nbands`.

Classifiers bind only at the qdisc root; class-level classifier requests are rejected. Child qdiscs can be grafted per band, and offload drivers are notified on replace, destroy, graft, and stats dump through `ndo_setup_tc`.

## Risks
Active-list correctness depends on child qdisc qlen transitions and `qlen_notify`; missed removal can leave stale classes in the DRR loop. `ets_qdisc_dequeue` warns for non-work-conserving child qdiscs when a peeked active class cannot produce a packet.

Configuration shrink purges removed child qdiscs and later drops references after unlocking; mistakes here would leak qdiscs or leave active-list nodes dangling. Hardware offload weight conversion derives percentages from quantum sums, so strict classes with zero quantum and mixed configurations must be interpreted carefully by drivers.

## Test/Build Signals
Build coverage is via `CONFIG_NET_SCH_ETS` and successful compilation of the `ets_qdisc_ops` module. Runtime signals include `tc qdisc add/change ... ets`, `tc class show`, `tc qdisc show`, strict-band ordering, DRR fairness across non-strict bands, filter classification, graft behavior, and driver `TC_SETUP_QDISC_ETS` callbacks when offload is enabled.
