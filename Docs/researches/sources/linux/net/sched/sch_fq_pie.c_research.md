# Research: sources/linux/net/sched/sch_fq_pie.c

## Purpose
`sch_fq_pie.c` implements Flow Queue PIE, a flow-isolating fair queue scheduler that applies PIE active queue management per flow. It shares the new-flow/old-flow DRR model with FQ-CoDel but performs PIE drop/mark decisions during enqueue and updates PIE probabilities on a timer.

## Important APIs/Data Structures
`struct fq_pie_sched_data` stores the classifier block, flow array, owning qdisc pointer, new/old flow lists, PIE parameters, ECN probability threshold, flow cursor, quantum, memory limit, memory usage, stats, and adaptive timer.

`struct fq_pie_flow` stores PIE variables, DRR deficit, backlog, qlen, flowchain node, and skb head/tail.

The main qdisc operations are `fq_pie_qdisc_enqueue`, `fq_pie_qdisc_dequeue`, `fq_pie_change`, `fq_pie_timer`, `fq_pie_init`, `fq_pie_reset`, and `fq_pie_destroy`. Netlink validation uses `fq_pie_policy`, including a quantum range of `1..1<<20`.

## Control Flow
Initialization applies PIE defaults, sets qdisc packet limit to 10,240, default quantum to device MTU, ECN probability threshold to 10 percent, flow count to 1,024, memory limit to 32 MiB, initializes new/old lists and the timer, applies optional netlink changes, obtains a classifier block, allocates flows, and starts the adaptation timer.

Enqueue classifies by explicit classid, external filter, or hash. It checks packet limit and memory pressure, then calls `pie_drop_early()` against the selected flow backlog. If PIE decides to mark and ECN is enabled within the configured probability threshold, it marks CE and enqueues. Enqueued packets update global qlen/backlog, memory usage, flow qlen/backlog, and activate an idle flow on the new-flow list with a fresh deficit.

Dequeue prefers new flows, then old flows. Flows with exhausted deficit receive another quantum and move to old flows. A dequeued skb reduces global and per-flow accounting, updates byte stats, and calls `pie_process_dequeue()` for delay/rate estimation.

The adaptive timer locks the root qdisc and processes at most 2,048 flows per round with `pie_calculate_probability()`, spreading probability updates across large flow tables.

## Dependencies
The file depends on `net/pie.h`, qdisc/classifier APIs, `linux/jhash.h`, vmalloc helpers, timers, netlink policies, skb hash helpers, ECN marking helpers, and qdisc tree locking.

## Integration Points
The qdisc registers as `fq_pie` and module alias `net-sch-fq-pie`. It accepts `TCA_FQ_PIE_*` attributes for limits, flows, target, update interval, alpha, beta, quantum, memory limit, ECN probability, ECN enable, bytemode, and dequeue-rate estimator.

External classifiers attach at the root and can choose flow slots. `tc -s` receives `tc_fq_pie_xstats` from `fq_pie_dump_stats`.

## Risks
`TCA_FQ_PIE_FLOWS` is immutable once flows are allocated. Timer locking touches the qdisc root lock from timer context; destroy must stop the timer with `timer_delete_sync()` after disabling updates.

Memory-limit enforcement is softer than packet limit handling: memory pressure increments `overmemory` but enqueue still depends on PIE drop/mark logic. Reset frees packets and reinitializes PIE vars, but global memory/qlen accounting must already be reset by the qdisc core path.

## Test/Build Signals
Build signals include successful compile against PIE helpers and qdisc registration. Runtime signals include `tc qdisc add ... fq_pie`, timer-driven probability updates, per-flow fairness, enqueue-time PIE drops, ECN marks when enabled, immutable flow-count rejection after allocation, limit shrink drops in `fq_pie_change`, and `tc -s` counters for packets_in, overlimit, overmemory, dropped, ecn_mark, new_flow_count, and flow-list lengths.
