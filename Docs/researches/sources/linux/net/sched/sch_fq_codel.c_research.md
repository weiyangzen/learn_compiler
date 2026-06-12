# Research: sources/linux/net/sched/sch_fq_codel.c

## Purpose
`sch_fq_codel.c` implements Fair Queue CoDel, combining stochastic flow hashing with per-flow CoDel active queue management. The scheduler is designed to isolate flows, prioritize new flows over old flows, avoid packet reordering within a flow, and control latency with CoDel drops or ECN marking.

## Important APIs/Data Structures
`struct fq_codel_sched_data` stores the optional classifier block, flow array, per-flow backlog array, flow count, quantum, packet/memory limits, CoDel parameters/stats, memory usage counters, and new/old flow lists.

`struct fq_codel_flow` stores a per-flow skb linked list, flowchain node, DRR deficit, and `struct codel_vars`.

Important functions include `fq_codel_classify()`, `fq_codel_enqueue()`, `fq_codel_drop()`, `fq_codel_dequeue()`, `dequeue_func()`, and `drop_func()`. `fq_codel_class_ops` exposes flow slots as classes for stats and classifier integration.

## Control Flow
Initialization sets defaults: qdisc packet limit 10,240, 1,024 flows, 32 MiB memory limit, drop batch size 64, MTU quantum, CoDel defaults, and ECN enabled. It may apply netlink changes before allocating the flow/backlog arrays, then obtains a classifier block.

Enqueue classifies by explicit classid, external filter, or skb hash. It records CoDel enqueue time, appends to the selected flow, updates per-flow backlog and global backlog, activates idle flows on the new-flow list, accounts true-size memory, and enforces packet and memory limits. Over-limit handling calls `fq_codel_drop()` to find the fattest flow by scanning `backlogs[]` and dropping a bounded batch from it.

Dequeue chooses from new flows first, then old flows. If a flow has no deficit, it receives another quantum and moves to old flows. Packet selection runs through `codel_dequeue()`, with callbacks that remove packets from the selected flow and account CoDel drops. Empty flows are moved or removed to prevent starvation.

Change operations update CoDel target, interval, ECN, CE threshold selector/mask, limit, quantum, drop batch size, memory limit, and immutable flow count before allocation. Excess queued traffic is dequeued and freed when limits shrink.

## Dependencies
The file depends on `net/codel.h`, `net/codel_impl.h`, `net/codel_qdisc.h`, qdisc/classifier APIs, netlink helpers, vmalloc allocation helpers, and skb hash and true-size accounting.

## Integration Points
The qdisc registers as `fq_codel` and module alias `net-sch-fq-codel`. It accepts `TCA_FQ_CODEL_*` netlink attributes and exposes qdisc-level and flow-slot stats through `tc_fq_codel_xstats`.

External classifiers attach at the root block and can select flow slots by classid. The class walk/dump paths let `tc` inspect active flow slots and CoDel state.

## Risks
`flows_cnt` can only be changed before arrays are allocated; later attempts fail. Limit changes trigger internal dequeue, so code must preserve backlog and memory accounting. The fattest-flow scan is O(flow count), mitigated by batched drops but still a latency risk under stress.

Per-flow memory usage is stored in the CoDel skb control block, so callers must not overlap incompatible qdisc cb usage. Dequeue-drop accounting crosses CoDel callbacks and qdisc tree backlog updates; mistakes show up as parent backlog drift.

## Test/Build Signals
Build signals include compilation with CoDel headers and registration of `fq_codel_qdisc_ops`. Runtime signals include `tc qdisc add ... fq_codel`, classifier-selected classids, packet-limit and memory-limit drops, CoDel ECN/drop behavior, CE threshold behavior, `drop_batch_size` effects, reset/destroy freeing flow arrays, and `tc -s` counters for new/old flow lengths, memory usage, overlimit drops, overmemory drops, ECN marks, and CoDel drop counts.
