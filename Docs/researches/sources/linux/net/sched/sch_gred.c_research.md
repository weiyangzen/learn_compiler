# Research: sources/linux/net/sched/sch_gred.c

## Purpose
`sch_gred.c` implements Generic Random Early Detection. It multiplexes packets into multiple RED virtual queues, called drop precedences, selected from low bits of `skb->tc_index`, with optional RIO and WRED behavior.

## Important APIs/Data Structures
`struct gred_sched` is the qdisc private state. It stores up to `MAX_DPs` virtual queues, mode flags, global RED flags, number of configured DPs, default DP, shared WRED variables, and optional offload command storage.

`struct gred_sched_data` is a virtual queue. It stores hard limit, DP index, per-VQ RED flags, byte/packet counters, per-VQ backlog, priority, RED parameters, RED variables, and RED stats.

The qdisc API is `gred_qdisc_ops` with enqueue, dequeue, reset, init, destroy, change, and dump. Netlink parsing uses `gred_policy`, `gred_vq_policy`, and `gred_vqe_policy`.

## Control Flow
Initialization requires table options, sets the qdisc byte limit from netlink or `tx_queue_len * mtu`, allocates offload storage if the device supports `ndo_setup_tc`, and applies table defaults with `gred_change_table_def()`.

Table configuration validates DP count/default DP, mode, and RED flags. It updates WRED/RIO mode, propagates global flags to existing VQs when needed, destroys VQs outside the new DP range, and sends offload replace.

Virtual queue configuration validates RED parameters and optional structured VQ flag updates, allocates a VQ if absent, clamps VQ limit to qdisc limit, initializes RED parameters/vars, then applies per-VQ flags.

Enqueue selects the DP from `skb->tc_index`, falling back to the default DP or pass-through tail FIFO if no default VQ exists. It computes average queue size, optionally adds lower-priority qavgs for RIO, applies RED action, marks ECN or drops as configured, then enqueues if the selected backlog plus packet length fits the VQ limit.

Dequeue removes from the shared qdisc FIFO, resolves the packet back to its VQ via `tc_index`, subtracts VQ backlog, and starts idle periods for per-VQ RED or shared WRED state.

## Dependencies
The file depends on RED helpers from `net/red.h`, qdisc core APIs, classifier metadata in `skb->tc_index`, ECN marking helpers, netlink attribute parsing, and qdisc offload helpers.

## Integration Points
The qdisc registers as `gred` and module alias `net-sch-gred`. It integrates with `tc` through old all-in-one GRED options and newer structured virtual queue list attributes.

Hardware offload uses `TC_SETUP_QDISC_GRED` commands for replace, destroy, and stats. Offload stats can adjust qdisc and VQ stats during dump.

## Risks
Packets whose `tc_index` does not map to an instantiated VQ either fall back to default or pass through; this makes classifier configuration critical. Dequeue relies on `tc_index` still identifying the VQ, so requeueing and metadata modification can skew VQ backlog.

WRED mode shares average state across VQs of the same priority; transitions between global and per-VQ RED flags are constrained and can be rejected. Offload dump mutates software stats even on driver failure, by design, which can surprise tests expecting pure read behavior.

## Test/Build Signals
Build signals include successful RED helper linkage and qdisc registration. Runtime signals include table initialization rejection for invalid DP/default settings, VQ parameter validation, RED probabilistic and forced drops/marks, ECN/harddrop flag behavior, RIO/WRED mode selection, default-DP fallback, `tc -s` stats for each VQ, and driver callbacks for `TC_SETUP_QDISC_GRED`.
