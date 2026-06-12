# Research: sources/linux/tools/sched_ext/scx_flatcg.bpf.c

## Purpose
This BPF scheduler implements flattened hierarchical cgroup CPU control. It compounds active cgroup weights into effective weights, schedules among runnable cgroups with virtual time, and schedules tasks within each cgroup using weighted vtime or FIFO mode.

## Important APIs/Data Structures
Key maps include percpu `stats`, percpu `cpu_ctx`, cgroup storage `cgrp_ctx`, task storage `task_ctx`, and hash `cgv_node_stash`. `cgv_tree` is a private BPF rbtree protected by `cgv_tree_lock`. Important structs are `fcg_cpu_ctx`, `fcg_cgrp_ctx`, `cgv_node`, and `fcg_task_ctx`.

## Control Flow
Task lifecycle callbacks maintain active weight sums and task vtime. `fcg_enqueue()` bypasses custom-affinity tasks to fallback/local DSQs or inserts normal tasks into per-cgroup DSQs. `cgrp_enqueued()` adds cgroups to the rbtree. `fcg_dispatch()` keeps the current cgroup until its slice expires or empties, charges unused/used time, then repeatedly calls `try_pick_next_cgroup()` to pop the lowest-vtime cgroup and move a task to local. Cgroup init creates per-cgroup DSQs and stash nodes.

## Dependencies
It depends on sched_ext cgroup callbacks, BPF cgroup/task storage, rbtree/list kfuncs, kptr exchange, DSQ kfuncs, common time and weight helpers, and compatibility wrappers.

## Integration Points
`scx_flatcg.c` supplies `nr_cpus`, slice duration, FIFO mode, and reads `stats` plus `hweight_gen`. `scx_flatcg.h` defines shared stat indices and cgroup context layout.

## Risks
The design knowingly trades exact hierarchical scheduling for flattened performance and can mishandle thundering-herd cgroups. Several paths are opportunistic and race-tolerant. Cgroup ID is used as a DSQ ID despite width caveats.

## Test/Build Signals
Runtime stats expose activation, hweight updates, enqueue races, cgroup selection, bad removals, and retry failures. `FCG_STAT_PNC_FAIL` and `FCG_STAT_BAD_REMOVAL` are important warning signals.
