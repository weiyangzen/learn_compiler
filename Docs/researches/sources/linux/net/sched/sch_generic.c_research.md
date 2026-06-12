# Research: sources/linux/net/sched/sch_generic.c

## Purpose
`sch_generic.c` contains generic packet scheduler infrastructure: qdisc allocation/lifetime, default qdisc attachment, transmit dequeue/requeue mechanics, built-in `noop`/`noqueue`/`pfifo_fast`, network device scheduler activation/deactivation, transmit watchdog handling, rate precomputation, and mini-qdisc RCU helpers.

## Important APIs/Data Structures
Global `default_qdisc_ops` initially points to `pfifo_fast_ops`. Built-in qdisc objects include `noop_qdisc`, `noop_qdisc_ops`, `noqueue_qdisc_ops`, and exported `pfifo_fast_ops`.

`struct pfifo_fast_priv` contains three `skb_array` rings for priority bands. `sch_default_prio2band` maps TC priorities to the three bands and is exported.

Core exported APIs include `qdisc_alloc()`, `qdisc_create_dflt()`, `qdisc_reset()`, `qdisc_put()`, `qdisc_put_unlocked()`, `dev_graft_qdisc()`, `dev_activate()`, `dev_deactivate()`, `mq_change_real_num_tx()`, `dev_qdisc_change_tx_queue_len()`, `psched_ratecfg_precompute()`, `psched_ppscfg_precompute()`, and mini-qdisc pair helpers.

## Control Flow
Transmit scheduling starts in `__qdisc_run()`, which repeatedly calls `qdisc_restart()` until the device transmit weight is consumed or the qdisc cannot send. `qdisc_restart()` dequeues an skb or skb list with `dequeue_skb()`, then transmits via `sch_direct_xmit()`.

`dequeue_skb()` prioritizes requeued GSO packets, handles bad-TX-queue skbs, respects stopped/frozen queues, bulk-dequeues when possible, and traces dequeue events. `sch_direct_xmit()` drops qdisc locks around validation and driver xmit, then requeues packets on busy or failed transmit.

Device lifecycle code initializes queues to `noop`, attaches default qdiscs on activation, transitions sleeping qdiscs to active qdiscs when carrier is present, deactivates queues to `noop`, waits for in-flight qdisc runs, optionally resets queues, and shuts down qdiscs on device teardown.

`pfifo_fast` enqueues by priority band into lockless skb arrays, dequeues from highest-priority non-empty band, supports tx queue length resizing, and uses per-CPU stats.

## Dependencies
This file depends on netdevice queue state, rtnetlink/RCU, skb array and ptr ring helpers, tracepoints, xfrm offload validation, BPF module reference helpers, qdisc locking/stat helpers, watchdog timers, linkwatch carrier events, and classifier mini-qdisc structures.

## Integration Points
Every qdisc implementation depends on this infrastructure for allocation, reference counting, reset/destroy sequencing, default child qdisc creation, queue activation, transmit scheduling, and stats/rate helpers.

Drivers integrate through `dev_hard_start_xmit()`, queue stop/wake state, watchdog `ndo_tx_timeout`, and default qdisc selection based on queue count and `IFF_NO_QUEUE`. Traffic-control classifier fast paths use `mini_qdisc_pair_*` to safely swap RCU-visible mini qdiscs.

## Risks
This file is concurrency-sensitive. Lock ordering between qdisc locks and netdev TX locks, `TCQ_F_NOLOCK` paths, state bits such as MISSED/DRAINING/SCHED/DEACTIVATED, and RCU qdisc replacement must remain consistent.

Queue accounting is split across normal stats, per-CPU stats, GSO requeue, and bad-TX-queue paths. Any missed qlen/backlog update can corrupt scheduler behavior. Default qdisc attach fallback to `noqueue` must avoid leaving devices with `noop` as their real operational qdisc. Mini-qdisc swaps require RCU grace-period discipline to prevent readers seeing partially updated filters.

## Test/Build Signals
Build signals include exports resolving for qdisc modules and successful compilation of built-in `pfifo_fast`, `noop`, and `noqueue`. Runtime signals include device activation/deactivation cycles, qdisc attach/detach, TX queue stop/wake behavior, NETDEV WATCHDOG timeout handling, `pfifo_fast` priority ordering and resizing, qdisc reference lifecycle under RCU, correct requeue on `NETDEV_TX_BUSY`, and stable stats under `TCQ_F_NOLOCK` and per-CPU stats configurations.
