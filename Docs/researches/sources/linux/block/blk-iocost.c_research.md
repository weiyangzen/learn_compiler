# Research: sources/linux/block/blk-iocost.c

## Purpose
`blk-iocost.c` implements the `io.cost` block-cgroup controller. It models I/O cost in virtual time, throttles bios to distribute device capacity proportionally across cgroups, adjusts the virtual rate based on saturation feedback, and exposes cgroup/user controls for weights, QoS targets, and cost-model coefficients.

## Important APIs And Data Structures
- `struct ioc`: per-device controller state, embedding `struct rq_qos`, QoS/model parameters, timer state, active iocg list, vrate state, and per-cpu stats.
- `struct ioc_gq`: per-device/per-cgroup state with weights, hierarchical weight snapshots, cursor for random-vs-sequential detection, vtime/debt state, wait queue, timer, and statistics.
- `struct ioc_cgrp`: per-cgroup defaults such as `dfl_weight`.
- Parameter structures: `struct ioc_params`, `struct ioc_margins`, `struct ioc_now`, `struct iocg_wait`.
- rq_qos hooks: `ioc_rqos_throttle()`, `ioc_rqos_merge()`, `ioc_rqos_done_bio()`, `ioc_rqos_done()`, `ioc_rqos_queue_depth_changed()`, `ioc_rqos_exit()`.
- Registration and policy hooks: `blk_iocost_init()`, `ioc_cpd_alloc/free()`, `ioc_pd_alloc/init/free/stat()`, `ioc_init()`, `ioc_exit()`.
- Userspace control files: `weight`, `cost.qos`, `cost.model`.

## Control Flow
The controller is registered as a blkcg policy at module init. A queue gets an `ioc` lazily through `blk_iocost_init()`, which allocates the controller, seeds per-cpu stats and timers, adds rq_qos hooks, and activates the blkcg policy. Per-cgroup queue state is then allocated and initialized through the `ioc_pd_*` callbacks.

On bio submission, `ioc_rqos_throttle()` is the key gate. It skips root or disabled cases, computes an absolute cost from operation type, size, and seek distance, activates the `iocg` if necessary, converts cost into current weighted virtual cost, and either commits the bio immediately or handles over-budget I/O. Over-budget bios are either charged as debt for priority-inversion-sensitive issuers or enqueued on the `iocg` wait queue until virtual time catches up.

Merge-time accounting runs through `ioc_rqos_merge()`, which can either charge the merge directly or convert the extra work into debt. Completion paths update `done_vtime`, latency met/missed counters, and request-wait time. Separately, the controller timer periodically refreshes vrate and weights, propagates usage statistics up the hierarchy, performs work-conservation by adjusting `inuse` weights, forgives long-lived debt on idle devices, and wakes throttled issuers when budget becomes available.

User control flows through cgroup files. `ioc_weight_write()` updates default or per-device weights and triggers `weight_updated()`. `ioc_qos_write()` can enable or disable the controller on a queue, freeze/quiesce the queue, toggle accounting flags, and update latency/vrate bounds. `ioc_cost_model_write()` similarly freezes the queue and updates the linear cost-model coefficients or switches between auto and user control.

## Dependencies
- Block cgroup framework and blkcg policy lifecycle.
- rq_qos and blk-mq freeze/quiesce hooks.
- blk-stat and request allocation timestamp accounting for latency feedback.
- Wait queues, hrtimers, timers, seqcount, per-cpu statistics, and tracepoints (`trace/events/iocost.h`).

## Integration Points
- Sits directly in the bio submission path through rq_qos, so all lower block drivers beneath an enabled queue are affected.
- Exposes controls and stats through cgroup files `io.weight`, `io.cost.qos`, and `io.cost.model`.
- Coordinates with writeback throttling defaults, enabling/disabling WBT based on whether `io.cost` is active.
- Relies on blkcg hierarchy traversal and per-queue blkg attachment to map bios to `iocg` state.

## Risks
- The controller mixes hierarchical weight propagation, virtual-time budgeting, debt handling, delay induction, and feedback control; small logic changes can produce nonlocal fairness or latency regressions.
- Locking spans `ioc->lock`, `iocg->waitq.lock`, timers, and per-cpu stats; incorrect synchronization can leave inactive groups with dangling debt or stale waiters.
- Queue freeze/quiesce around control writes is essential. Missing it would race parameter changes with active dispatch.
- The linear cost model is heuristic. Poor coefficients or broken auto-detection can make the controller technically correct but practically harmful.

## Test/Build Signals
- Build signals: module init/exit and many exported cgroup file paths make this feature sensitive to `CONFIG_BLK_CGROUP`, rq_qos, and blk-mq configurations.
- Runtime signals: sysfs/cgroup file outputs, `iocost` tracepoints, and latency met/missed counters are the main observability surface.
- Strong tests include multi-cgroup fairness under mixed random/sequential workloads, debt scenarios from reclaim or root-issued bios, parameter writes during load, queue-depth changes, and enable/disable transitions with WBT interaction.
