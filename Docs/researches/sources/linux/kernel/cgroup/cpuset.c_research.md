# Research: sources/linux/kernel/cgroup/cpuset.c

## Purpose
This file implements the cpuset cgroup controller, which constrains task CPU affinity and NUMA memory placement and coordinates those constraints with scheduler domains, CPU and memory hotplug, task migration, memory policy rebinding, and cgroup v2 partition roots.

## Important APIs and Data Structures
The central object is `struct cpuset`, with `top_cpuset` as the root state. Important masks include `cpus_allowed`, `effective_cpus`, `exclusive_cpus`, `effective_xcpus`, `mems_allowed`, and `effective_mems`. Global state includes `subpartitions_cpus`, `isolated_cpus`, `force_sd_rebuild`, `update_housekeeping`, `cpuset_mutex`, `cpuset_top_mutex`, and `callback_lock`.

Public/internal integration APIs include `cpuset_lock()`, `cpuset_full_lock()`, `cpuset_cpus_allowed()`, `cpuset_mems_allowed()`, `cpuset_current_node_allowed()`, `cpuset_nodes_allowed()`, `cpuset_update_active_cpus()`, `cpuset_update_tasks_cpumask()`, `cpuset_update_tasks_nodemask()`, `cpuset_update_flag()`, `cpuset_write_resmask()`, `cpuset_common_seq_show()`, `inc_dl_tasks_cs()`, and `dec_dl_tasks_cs()`. The registered subsystem is `cpuset_cgrp_subsys`.

## Control Flow
Control-file writes enter through `cpuset_write_resmask()` for `cpus`, `mems`, and `cpus.exclusive`, or `cpuset_partition_write()` for `cpus.partition`. The code builds a trial cpuset, validates it with `validate_change()` and partition-specific checks, then commits masks under `callback_lock`. CPU changes propagate through `update_cpumasks_hier()`, which recomputes effective masks, updates tasks, and marks scheduler domains for rebuild. Memory changes go through `update_nodemask()` and `update_nodemasks_hier()`, then rebind task and VMA memory policies and optionally queue page migration work.

Partition state transitions flow through `update_prstate()`, `update_parent_effective_cpumask()`, and the remote partition helpers. They allocate or return exclusive CPUs, update `isolated_cpus`, notify `cpus.partition`, and request scheduler-domain or housekeeping updates. Task migration is split across `cpuset_can_attach()`, `cpuset_attach()`, and cancellation paths, with deadline bandwidth accounting handled before commit. Hotplug enters through `cpuset_update_active_cpus()` or the memory-node notifier, then `cpuset_handle_hotplug()` synchronizes the root masks, updates descendants, and rebuilds sched domains when needed.

## Dependencies
The file depends on cgroup core css/taskset iteration, scheduler affinity and deadline bandwidth APIs, scheduler-domain partitioning, CPU hotplug locks, housekeeping isolation masks, memory policy rebinding, NUMA node state, task work, workqueues, LSM scheduler permission checks, and cgroup v1 helpers from cpuset-specific companion code.

## Integration Points
`cpuset_cgrp_subsys` registers cgroup lifecycle, attach, fork, bind, legacy, and default-hierarchy cftype callbacks. The default hierarchy exposes `cpus`, `mems`, `cpus.effective`, `mems.effective`, `cpus.partition`, `cpus.exclusive`, `cpus.exclusive.effective`, `cpus.subpartitions`, and `cpus.isolated`. Scheduler code calls cpuset affinity and fallback helpers; memory allocation and OOM code query mems-allowed helpers; hotplug code calls cpuset active CPU and node tracking paths.

## Risks
The locking order is critical: `cpuset_top_mutex`, CPU hotplug lock, `cpuset_mutex`, then `callback_lock`. Partition updates can affect sibling and descendant masks, scheduler domains, housekeeping CPUs, and task affinity, so missed propagation can leave tasks with invalid or stale masks. CPU hotplug must avoid passing offline CPUs to scheduler-domain rebuilds. Memory migration is asynchronous, so refcounting and flush task work must preserve `mm_struct` lifetime. Cgroup v1 and v2 behavior diverge, especially for effective masks, partition roots, and load balancing.

## Test and Build Signals
Build coverage requires `CONFIG_CPUSETS`, SMP and non-SMP variants, NUMA memory policy support, CPU hotplug, and optional `CONFIG_CPUSETS_V1`. Runtime signals include writing cpuset cgroup files, migrating tasks, creating local and remote v2 partitions, toggling isolated partitions, exercising CPU and memory hotplug, verifying `/proc/<pid>/status` memory masks, checking scheduler-domain rebuild warnings, and testing deadline tasks during cpuset moves.
