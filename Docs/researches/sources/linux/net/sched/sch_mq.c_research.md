# Research: sources/linux/net/sched/sch_mq.c

## Purpose

`sch_mq.c` implements the root `mq` qdisc for multiqueue devices. It is a classful wrapper that creates and manages one child qdisc per TX queue, aggregates their stats, and delegates actual packet queueing to per-queue qdiscs selected by the networking stack.

## Important APIs/Data Structures

- Uses `struct mq_sched` from scheduler private headers to hold an array of child qdisc pointers during setup.
- Shared exported helpers include `mq_init_common()`, `mq_destroy_common()`, `mq_attach()`, `mq_dump_common()`, `mq_select_queue()`, `mq_leaf()`, `mq_find()`, `mq_dump_class()`, `mq_dump_class_stats()`, and `mq_walk()`.
- `mq_offload()` and `mq_offload_stats()` communicate with drivers using `TC_SETUP_QDISC_MQ`.
- `mq_class_ops` maps class minor `N` to TX queue `N - 1`.

## Control Flow

`mq_init_common()` requires a root qdisc on a multiqueue device, allocates an array sized by `dev->num_tx_queues`, creates a default child qdisc for each TX queue, marks each child `TCQ_F_ONETXQUEUE | TCQ_F_NOPARENT`, and sets `TCQ_F_MQROOT`.

`mq_init()` invokes common setup and then sends a create offload command. `mq_attach()` grafts each preallocated child to the matching `netdev_queue`, adds real queues to the qdisc hash, and frees the temporary array.

Grafting a class deactivates the device if it is up, grafts the new qdisc onto the selected TX queue, marks new child flags, reactivates the device, and notifies offload helpers. Dumping aggregates all child qdisc byte, packet, queue, and qlen stats while accounting for lockless and locked child qdiscs.

## Dependencies

- Multiqueue netdevice APIs: `netif_is_multiqueue()`, `netdev_get_tx_queue()`, `dev_graft_qdisc()`, `dev_activate()`, and `dev_deactivate()`.
- Qdisc creation, hashing, reference, and stats helpers.
- Offload helpers `qdisc_offload_dump_helper()` and `qdisc_offload_graft_helper()`.
- External `mq_change_real_num_tx` is referenced by `mq_qdisc_ops`.

## Integration Points

- `mq_qdisc_ops` is exported as a qdisc ops object with id `mq`.
- Several helpers are exported in namespace `NET_SCHED_INTERNAL`, allowing qdiscs such as `mqprio` to reuse multiqueue class behavior.
- Hardware offload commands are `TC_MQ_CREATE`, `TC_MQ_DESTROY`, `TC_MQ_STATS`, and `TC_MQ_GRAFT`.

## Risks

- Class minors are 1-based while TX queues are 0-based; off-by-one mistakes can graft or report the wrong queue.
- Child qdisc stats aggregation must lock each child correctly, including lockless qdiscs with per-CPU stats.
- Init failures after some child qdiscs are created rely on destroy cleanup of the partially filled `priv->qdiscs` array.
- The listed snapshot has a duplicated `return -1;` in `mq_dump_class_stats()`, which is unreachable but a code-quality signal.

## Test/Build Signals

- Build should resolve `struct mq_sched` and `mq_change_real_num_tx` from scheduler private headers.
- Functional tests require a multiqueue device and `tc qdisc replace dev DEV root mq`.
- Class walking and `tc -s class show` should report one class per TX queue.
- Graft tests can replace the qdisc under a single TX queue and verify stats and queue selection.
