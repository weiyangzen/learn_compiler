# Research: sources/linux/net/sched/sch_fq.c

## Purpose
`sch_fq.c` implements the `fq` fair queue packet scheduler with per-flow pacing. It is optimized for locally generated traffic where packets often carry an associated socket, allowing flow identity and pacing rates to come from `struct sock`.

## Important APIs/Data Structures
`struct fq_sched_data` is the qdisc private state. It contains pacing configuration, flow limits, horizon/CE threshold settings, per-band DRR state, the internal fast-path queue, a delayed-flow RB tree, a watchdog, hash-table roots, and statistics.

`struct fq_flow` stores per-flow packet queues. Packets with monotonic send times are kept in a linked FIFO; out-of-order timestamps are kept in `t_root` RB tree. The same structure also stores socket identity, credits, band, delayed-tree node, and next packet time.

`struct fq_skb_cb` uses qdisc skb control data to cache `time_to_send` and band. `fq_flow_cachep` is a module-level slab cache for flow allocation.

The qdisc API is `fq_qdisc_ops` with enqueue, dequeue, reset, destroy, change, dump, and dump_stats. Netlink configuration is validated by `fq_policy`.

## Control Flow
Initialization sets packet and per-flow limits, MTU-derived quantum defaults, three band weights, socket pacing enabled by default, a ten-second horizon with horizon drops enabled, a default CE threshold, and initializes the watchdog. It then allocates the RB-root hash table with `fq_resize()`.

Enqueue maps skb priority to one of three bands, rejects over-band-limit traffic, computes `time_to_send` from current time or `skb->tstamp`, enforces the future horizon, and classifies the packet. Classification uses socket pointer identity for full sockets, hashes orphan/listener/TCP_CLOSE cases, may select the internal fast path, otherwise looks up or allocates a flow in a per-bucket RB tree. Flow queues are activated onto new-flow lists when needed.

Dequeue first drains the internal fast-path queue. It then unthrottles delayed flows whose time has arrived, rotates among bands with per-band credits, prefers new flows, enforces per-flow credits, delays packets whose `time_next_packet` is still in the future, and updates socket or qdisc pacing state after transmission. A watchdog is scheduled when only delayed flows remain.

Configuration changes parse `TCA_FQ_*` attributes, update limits/rates/prio map/weights/horizon/offload horizon, optionally resize the hash table outside the tree lock, and dequeue excess packets if the packet limit was lowered.

## Dependencies
The implementation depends on core qdisc APIs, RB-tree helpers, `qdisc_watchdog`, socket and TCP state helpers, skb hash/timestamp fields, netlink policies, per-device pacing offload horizon, and the exported `sch_default_prio2band` map.

## Integration Points
`fq` registers as `net-sch-fq`. It integrates with TCP and other transports through `sk_pacing_rate`, `sk_max_pacing_rate`, and `sk_pacing_status`, and with ETF/EDT-style scheduling through `skb->tstamp`.

It exposes `tc` controls for packet limits, flow limits, quantum, initial quantum, max rate, orphan mask, refill delay, low-rate threshold, CE threshold, timer slack, horizon, horizon drop behavior, priority map, band weights, and hardware offload horizon.

## Risks
The scheduler relies on delicate ordering between linked-list and RB-tree packet queues. Incorrect timestamp ordering, `skb->dev` restoration after RB removal, or flow detachment state can corrupt queue behavior.

Concurrency and lifetime risks center on socket pointer reuse, flow garbage collection, qdisc tree locking during resize, and delayed-flow watchdog scheduling. The fast path has strict conditions; relaxing them can violate ordering or pacing invariants. Horizon handling can either drop or cap future timestamps, so changes affect both correctness and latency.

## Test/Build Signals
Build signals include successful creation/destruction of `fq_flow_cachep` and registration of `fq_qdisc_ops`. Runtime signals include `tc qdisc add ... fq`, per-socket pacing behavior, delayed dequeue/watchdog wakeups, priority band weights, `TCA_FQ_PRIOMAP` and `TCA_FQ_WEIGHTS` validation, flow-limit drops, horizon drops/caps, CE marking after threshold, and sane `tc -s qdisc` counters for throttled flows, inactive flows, allocation errors, band drops, and fastpath packets.
