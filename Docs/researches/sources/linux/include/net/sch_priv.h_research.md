# Research: sources/linux/include/net/sch_priv.h

## Purpose
This private scheduler header exposes shared helpers for multi-queue qdisc implementations.

## Important APIs/data structures
- `struct mq_sched` stores an array of child `Qdisc *` objects.
- `mq_init_common()` initializes a multi-queue qdisc using an optional netlink attribute and child qdisc ops.
- `mq_destroy_common()`, `mq_attach()`, and `mq_dump_common()` provide lifecycle and dump behavior.
- `mq_select_queue()`, `mq_leaf()`, `mq_find()`, `mq_dump_class()`, `mq_dump_class_stats()`, and `mq_walk()` implement class-like access to per-queue leaves.

## Control flow
The header does not implement behavior, but its API implies the normal multi-queue lifecycle: initialize child qdiscs, attach them to netdev queues, expose each queue as a class, dump state/statistics through TC, and destroy children on teardown.

## Dependencies
It includes `<net/sch_generic.h>` and therefore depends on `Qdisc`, TC message types, netlink extended acknowledgements, stats dump objects, and qdisc walkers.

## Integration points
The helpers integrate `mq`-style qdiscs with generic TC class operations and netdev transmit queues. They are intended for scheduler code that wants common multi-queue behavior without duplicating per-queue class plumbing.

## Risks
Child qdisc ownership and queue mapping must stay synchronized with `real_num_tx_queues`. Dump and walk helpers must present stable class identifiers while qdiscs can be replaced or resized.

## Test/build signals
Compile coverage comes from multi-queue scheduler implementations. Runtime signals include `tc qdisc show` and class/stat dumps on multiqueue devices, plus queue-count changes that trigger attach or real-num-tx updates.
