# Research: sources/linux/kernel/cgroup/cpuset-v1.c

## Purpose

`cpuset-v1.c` implements legacy cpuset behavior for cgroup v1. It provides legacy cpuset control files, memory-pressure accounting, v1-specific validation rules, hotplug task migration behavior, spread flag updates, `/proc/<pid>/cpuset`, clone-children inheritance, and legacy scheduler-domain generation.

## Important APIs and Data Structures

- `struct cpuset_remove_tasks_struct` packages async work to migrate tasks out of an emptied cpuset after hotplug changes.
- `struct fmeter` operations `fmeter_init()`, `fmeter_markevent()`, `fmeter_getrate()`, and `fmeter_update()` implement the legacy `memory_pressure` low-pass event-rate meter.
- `cpuset_memory_pressure_enabled` gates memory-pressure collection; `__cpuset_memory_pressure_bump()` records direct reclaim events for the current task's cpuset.
- File handlers `cpuset_read_u64()`, `cpuset_write_u64()`, `cpuset_read_s64()`, and `cpuset_write_s64()` implement legacy cftype read/write behavior for flags and scheduler relax-domain level.
- v1 policy hooks include `cpuset1_validate_change()`, `cpuset1_cpus_excl_conflict()`, `cpuset1_hotplug_update_tasks()`, `cpuset1_update_task_spread_flags()`, `cpuset1_update_tasks_flags()`, `cpuset1_init()`, and `cpuset1_online_css()`.
- Scheduler-domain generation uses `cpuset1_generate_sched_domains()`, `update_domain_attr_tree()`, per-cpuset `struct uf_node`, `alloc_sched_domains()`, and `struct sched_domain_attr`.
- `cpuset1_files[]` is the legacy cftype array for files such as `cpus`, `mems`, `effective_cpus`, `effective_mems`, `cpu_exclusive`, `mem_exclusive`, `mem_hardwall`, `sched_load_balance`, `sched_relax_domain_level`, `memory_migrate`, `memory_pressure`, `memory_spread_page`, `memory_spread_slab`, and root-only `memory_pressure_enabled`.

## Control Flow

Memory pressure starts when reclaim calls `__cpuset_memory_pressure_bump()`. The function RCU-locks, finds the current task's cpuset, and marks an event in its `fmeter`. Reads of `memory_pressure` call `fmeter_getrate()`, which decays old events and returns the recent scaled rate. The root-only `memory_pressure_enabled` file toggles collection globally.

Legacy file writes enter through cgroup cftype dispatch into `cpuset_write_u64()` or `cpuset_write_s64()`. These handlers take `cpuset_full_lock()`, reject offline cpusets, dispatch by `cft->private`, update cpuset flags through common `cpuset_update_flag()`, or update `relax_domain_level`. Several files print one-time deprecation warnings and map userspace values onto shared cpuset flag bits.

When spread flags change, `cpuset1_update_tasks_flags()` iterates tasks in the cpuset with `css_task_iter` and applies page/slab spread flags through `cpuset1_update_task_spread_flags()`. The task-level helper exits early if the cpuset subsystem is on the default hierarchy because these semantics are legacy-only.

Hotplug updates call `cpuset1_hotplug_update_tasks()`, which updates configured and effective CPU/memory masks under callback locking, then updates task CPU or memory masks if the cpuset still has resources. If the cpuset becomes empty and still has populated css-sets, it pins the css and schedules async work. The worker calls `remove_tasks_in_empty_cpuset()`, finds the nearest ancestor with non-empty CPU and memory masks, and transfers tasks there with `cgroup_transfer_tasks()`.

Validation in `cpuset1_validate_change()` enforces legacy hierarchy rules. Children must remain subsets of the trial cpuset, the trial cpuset must remain a subset of its parent, and populated cpusets cannot transition from non-empty CPU or memory masks to empty masks. `cpuset1_cpus_excl_conflict()` rejects overlapping CPUs when either sibling has CPU exclusivity.

On css online, `cpuset1_online_css()` initializes inherited spread flags from the parent. If `CGRP_CPUSET_CLONE_CHILDREN` is set, it refuses to clone when siblings are exclusive; otherwise it copies parent CPU and memory masks into the child under callback locking.

Scheduler-domain generation either returns one top-level load-balanced domain or scans descendants for load-balanced cpusets, merges overlapping CPU masks using union-find, allocates domain masks and attributes, intersects domains with housekeeping CPUs, and propagates maximum relax-domain levels from each domain subtree.

## Dependencies

This file depends on `cgroup-internal.h` for generic transfer and cgroup plumbing and on `cpuset-internal.h` for the cpuset structure, flags, file type identifiers, traversal macros, and common cpuset prototypes. It uses generic css task iteration, cgroup path rendering, cgroup task transfer, RCU, workqueues, cpumask/nodemask helpers, scheduler-domain allocation, housekeeping CPU masks, union-find, and cpuset locking helpers.

The implementation is compiled only when `CONFIG_CPUSETS_V1` is enabled. Some functions have additional conditional behavior for `CONFIG_SMP` and `CONFIG_PROC_PID_CPUSET`.

## Integration Points

- Generic cgroup cftype dispatch invokes the read/write handlers in `cpuset1_files[]`.
- Common cpuset code calls the v1 hooks declared in `cpuset-internal.h` during validation, online, hotplug, initialization, and task flag updates.
- The scheduler consumes domains and attributes returned by `cpuset1_generate_sched_domains()`.
- The VM/reclaim path can call `__cpuset_memory_pressure_bump()` when legacy memory-pressure collection is enabled.
- Procfs uses `proc_cpuset_show()` to expose `/proc/<pid>/cpuset` when configured.
- Hotplug migration uses `cgroup_transfer_tasks()`, so cpuset v1 can trigger full cgroup task migration from workqueue context.

## Risks

- Hotplug empty-cpuset handling intentionally defers `cgroup_transfer_tasks()` to workqueue context. Making it synchronous would mix cpuset hotplug locks with full cgroup migration and risks deadlocks.
- `cpuset1_validate_change()` relies on RCU traversal and cpuset locks held by callers. Calling it without the expected locking can race child state changes.
- Legacy configured and effective masks are kept equal in v1 updates. Accidentally applying default-hierarchy inheritance semantics here would change legacy ABI behavior.
- Scheduler-domain generation has subtle traversal pruning. Incorrect skip conditions can miss child load-balanced cpusets or produce overlapping/empty domains.
- `memory_pressure` uses fixed-point 32-bit arithmetic with caps. Changing constants or removing `FM_MAXCNT`/`FM_MAXTICKS` protections can overflow or alter a legacy userspace-visible metric.
- Clone-children behavior refuses to clone when siblings are exclusive. Relaxing that would affect compatibility and exclusivity guarantees.

## Test and Build Signals

- Build with `CONFIG_CPUSETS_V1=y`, `CONFIG_SMP=y`, and `CONFIG_PROC_PID_CPUSET=y` to cover legacy files, scheduler-domain paths, and proc output.
- Runtime tests should mount legacy cpuset, read/write every `cpuset1_files[]` entry, verify deprecation-only files still work, and check `memory_pressure_enabled` plus `memory_pressure` reporting.
- Validate hierarchy behavior by creating parent/child cpusets, trying parent mask shrink operations that would violate child subsets, testing populated cpusets with empty masks, and checking CPU-exclusive sibling conflicts.
- Exercise CPU and memory hotplug or simulated mask removal to confirm tasks move from emptied cpusets to a non-empty ancestor.
- Scheduler-domain tests should toggle `sched_load_balance` and `sched_relax_domain_level`, create overlapping and disjoint cpuset CPU masks, and verify domain counts and housekeeping CPU filtering.
