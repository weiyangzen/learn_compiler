# Research: sources/linux/mm/vmstat.c

## Purpose

`vmstat.c` maintains Linux VM accounting for zones, nodes, NUMA events, VM events, page allocator diagnostics, and user-visible `/proc` and debugfs views. It trades exactness for low overhead by accumulating many updates in per-CPU differentials and periodically folding them into atomic zone/node/global counters.

## Important APIs/Data Structures

- Global counters: `vm_zone_stat[]`, `vm_node_stat[]`, and `vm_numa_event[]`.
- Event counters: per-CPU `vm_event_states`, exported through `all_vm_events()` and folded by `vm_events_fold_cpu()`.
- Fast update APIs: `__mod_zone_page_state()`, `__mod_node_page_state()`, `mod_zone_page_state()`, `mod_node_page_state()`, `inc_*_page_state()`, and `dec_*_page_state()`.
- Folding APIs: `refresh_cpu_vm_stats()`, `cpu_vm_stats_fold()`, `drain_zonestat()`, `quiet_vmstat()`, and `vmstat_flush_workqueue()`.
- Threshold helpers: `calculate_pressure_threshold()`, `calculate_normal_threshold()`, `refresh_zone_stat_thresholds()`, and `set_pgdat_percpu_threshold()`.
- Reporting tables: `vmstat_text[]` maps stat enum positions to `/proc/vmstat` names.
- Diagnostics: `fragmentation_index()`, `extfrag_for_order()`, `fragmentation_op`, `pagetypeinfo_op`, `zoneinfo_op`, and debugfs `extfrag` seq files.
- Initialization: `init_mm_internals()` creates `mm_percpu_wq`, proc entries, sysctls, hotplug callbacks, and the shepherd timer; `vmstat_late_init()` refreshes thresholds after late boot.

## Control Flow

Counter updates enter through per-zone or per-node modification helpers. On SMP builds, small deltas are stored in per-CPU `s8` diff arrays until a threshold is crossed, then folded into zone/node atomic counters. `refresh_cpu_vm_stats()` periodically drains current-CPU diffs for all zones and nodes, optionally decaying per-CPU page high values and draining stale NUMA remote pagesets.

`vmstat_update()` reschedules itself only if a refresh changed counters. `vmstat_shepherd()` scans online CPUs whose workers are idle and queues immediate work when `need_update()` finds pending diffs, skipping isolated CPUs to reduce interference. CPU hotplug disables per-CPU delayed work on down-prep, folds dead CPU counters, refreshes thresholds, and maintains `N_CPU` node state.

User reads of `/proc/vmstat` allocate a snapshot array in `vmstat_start()`, fold NUMA events, gather zone/node/system/event counters, and print each line with names from `vmstat_text[]`. `/proc/buddyinfo`, `/proc/pagetypeinfo`, and `/proc/zoneinfo` walk online nodes and zones through seq operations.

## Dependencies

This file depends on mm core structures (`zone`, `pglist_data`, per-CPU pagesets, free areas), CPU hotplug, workqueues, procfs, debugfs, sysctl, NUMA configuration, compaction configuration, page owner instrumentation, and VM event definitions from headers included by `linux/vmstat.h` and `internal.h`.

## Integration Points

Allocator, reclaim, zsmalloc, workingset, zswap, migration, and compaction code update counters exposed here. `init_mm_internals()` is an mm bootstrap hook, not a standalone module initializer. The exported counter arrays and update functions are shared with other mm components. The `/proc/sys/vm/stat_interval`, `/proc/sys/vm/stat_refresh`, and `/proc/sys/vm/numa_stat` sysctls provide runtime control and diagnostics.

## Risks

The main correctness risk is counter drift: per-CPU diffs can be stale, transiently negative, or delayed by isolated CPUs and NOHZ behavior. Threshold changes must preserve `s8` diff bounds. Locking and preemption rules differ between `CONFIG_HAVE_CMPXCHG_LOCAL`, PREEMPT_RT, and fallback IRQ-disabled paths. Diagnostic seq files walk allocator state under locks and must avoid long lock hold times. `vmstat_text[]` must stay aligned with enum counts, enforced by `BUILD_BUG_ON`.

## Test/Build Signals

Build coverage depends heavily on `CONFIG_SMP`, `CONFIG_PROC_FS`, `CONFIG_NUMA`, `CONFIG_COMPACTION`, `CONFIG_DEBUG_FS`, and many stat-producing feature configs. Useful runtime signals include `/proc/vmstat`, `/proc/zoneinfo`, `/proc/buddyinfo`, `/proc/pagetypeinfo`, `/proc/sys/vm/stat_refresh`, and debugfs `extfrag/*`. Warnings from `vmstat_refresh()` about negative counters indicate accounting imbalance.
