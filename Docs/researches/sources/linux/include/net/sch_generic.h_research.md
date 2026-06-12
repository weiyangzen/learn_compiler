# Research: sources/linux/include/net/sch_generic.h

## Purpose
This header defines the generic traffic-control queueing discipline framework: `Qdisc`, class operations, classifier protocol operations, qdisc queues, statistics helpers, locking helpers, offload hooks, and packet enqueue/dequeue/drop utilities.

## Important APIs/data structures
- `struct Qdisc` is the core qdisc object, carrying enqueue/dequeue callbacks, flags, queue state, stats, device queue linkage, refcounting, RCU lifetime, locks, and private data.
- `struct Qdisc_ops` and `struct Qdisc_class_ops` define qdisc implementations, class manipulation, filter blocks, dump/stat callbacks, and attach/change hooks.
- `struct tcf_proto`, `struct tcf_chain`, and `struct tcf_block` describe classifier chains, shared blocks, offload state, and lifetime locks.
- `struct qdisc_skb_cb` and `struct tc_skb_cb` use `skb->cb` for packet length, class id, conntrack marks, and drop reason.
- Helpers cover refcounts, run state, root locks, queue length, class hashes, packet length calculation, stats updates, drop queuing, rate configuration, and `mini_Qdisc` pairs.

## Control flow
Transmit scheduling begins when enqueue paths update packet length/statistics and append to a qdisc queue. `qdisc_run_begin()` arbitrates execution: lockless qdiscs use `seqlock` and `QDISC_STATE_MISSED`, while locked qdiscs use the `running` boolean under the root lock. Dequeue helpers pull from deferred GSO/peek queues or implementation callbacks, update backlog/basic stats, and return packets or drop lists for deferred freeing.

## Dependencies
The file pulls in netdevice, packet scheduler/classifier UAPI, per-CPU stats, dynamic queue limits, RCU, xarray, flow offload, rtnetlink, gen stats, workqueue, mutex/rwsem, and qdisc drop-reason definitions. It references `sk_buff`, `net_device`, `netdev_queue`, `gnet_dump`, `flow_block`, `netlink_ext_ack`, and classifier/offload types.

## Integration points
This is the common contract for all qdisc modules, classifier implementations, netdevice scheduler lifecycle (`dev_init_scheduler`, `dev_activate`, `dev_deactivate`), rtnetlink TC dump/change paths, hardware offload helpers, and ingress/clsact mini qdiscs. `sch_priv.h` builds on it for multi-queue qdiscs.

## Risks
Locking and memory ordering are central risks: `TCQ_F_NOLOCK`, `QDISC_STATE_MISSED`, and root-lock rules must match callback behavior. Stats may be per-CPU or global, so mixing helpers can corrupt counters. `skb->cb` layout is constrained and validated with build-time checks. Drop handling must respect deferred freeing when qdisc locks are held.

## Test/build signals
Build with `CONFIG_NET_SCHED`, `CONFIG_NET_CLS_ACT`, `CONFIG_NET_XGRESS`, and offload-capable drivers exercises alternate inline paths. Runtime signals include `tc qdisc` add/change/delete/dump, classifier attach/remove, qdisc reset during device deactivate, qdisc offload dumps, and lockdep under concurrent enqueue/dequeue.
