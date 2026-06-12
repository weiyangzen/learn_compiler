# Research: sources/linux/net/sched/sch_teql.c

## Purpose

`sch_teql.c` implements the True/Trivial Link Equalizer qdisc. It creates one or more virtual `teql%d` master netdevices and matching qdisc ops that distribute outgoing master packets across slave qdiscs in a round-robin style.

## Important APIs/Data Structures

- `struct teql_master` combines dynamically registered `Qdisc_ops`, the virtual master `net_device`, circular slave qdisc list, module list entry, and transmit counters.
- `struct teql_sched_data` is per-slave qdisc state: next slave pointer, owning master, and a local skb queue.
- `teql_enqueue()`, `teql_dequeue()`, `teql_reset()`, `teql_destroy()`, and `teql_qdisc_init()` implement the qdisc attached to slave devices.
- `teql_master_xmit()`, `teql_master_open()`, `teql_master_close()`, `teql_master_stats64()`, and `teql_master_mtu()` implement the virtual master device.
- `teql_resolve()` and `__teql_resolve()` perform neighbor/header resolution before transmitting on a selected slave.
- `teql_init()` and `teql_exit()` allocate/register master devices and register/unregister their per-master qdisc ops.

## Control Flow

Module init allocates `max_equalizers` virtual netdevices named `teql%d`, sets each up with `teql_master_setup()`, registers the netdevice, fills the qdisc id from the device name, registers its qdisc ops, and links it into `master_dev_list`.

Attaching a `teql*` qdisc to a slave validates root-qdisc usage, rejects loops back to the master, checks header length and device capability/MTU compatibility, initializes the local skb queue, and inserts the qdisc into the master's circular slave list. The first slave seeds master MTU and flags; later slaves can narrow master capabilities while the master is down.

Slave enqueue appends packets up to the slave device `tx_queue_len`. Slave dequeue serves the local queue; if empty, it makes the master point at that slave and wakes the master device queue. Master transmit walks the circular slave list from the current start, skips inactive/stopped slaves, resolves link-layer headers if needed, tries the slave TX lock, transmits via `netdev_start_xmit()`, updates counters, and advances the round-robin pointer. If neighbor resolution needs the skb, it retries with `skb_res`; if all candidates are busy, it stops the master queue.

Destroy removes a slave qdisc from the master's circular list, purges its queue, and resets the master queue when the last slave is removed. Module exit unregisters qdiscs and netdevices and frees the master devices.

## Dependencies

This file depends on qdisc core, netdevice registration and TX queue APIs, neighbor and destination cache resolution, link-layer header construction, rtnetlink-visible stats/MTU hooks, module parameters, and standard skb queues.

## Integration Points

The virtual master is a netdevice with `ndo_start_xmit` and related netdev ops. Each master also provides a qdisc id equal to the master device name, so users attach that qdisc to real slave devices. The qdisc and virtual netdevice cooperate through `master->slaves`, queue wake/stop calls, and shared transmit counters.

## Risks

TEQL assumes compatible slave link-layer properties; mismatched MTU/header/capability handling can lead to invalid packets. The circular slave list is manually maintained and must handle first/last removal correctly. Neighbor resolution can consume or defer packets and requires careful skb header adjustment during retries. The qdisc is intended as a root qdisc; non-root use is rejected. A stopped or frozen slave can cause the master queue to stop and depend on later wakeups.

## Test/Build Signals

Build signals are successful compilation with net scheduler and netdevice support. Runtime signals include creation of `teql0` by default, successful attachment of the corresponding qdisc as root on compatible slaves, master open failing without slaves, master MTU becoming the minimum slave MTU, packets distributing across available running slaves, and TX stats increasing on the virtual master.
