# Research: sources/linux/fs/resctrl/monitor.c

## Purpose
This file implements resctrl monitoring: RMID allocation/reuse, limbo cleanup for dirty RMIDs, monitor event reads, MBM bandwidth accounting, MBA software-controller feedback, optional assignable MBM hardware counters, and monitor-resource initialization.

## Important APIs and Data Structures
- `struct rmid_entry` tracks a CLOSID/RMID pair, dirty/busy domain count, and free-list membership.
- `rmid_free_lru`, `rmid_limbo_count`, `rmid_ptrs`, and optional `closid_num_dirty_rmid` implement RMID lifecycle.
- `alloc_rmid()`, `free_rmid()`, `setup_rmid_lru_list()`, and `free_rmid_lru_list()` provide RMID allocation APIs to group creation/removal code.
- `__check_limbo()`, `cqm_handle_limbo()`, and `cqm_setup_limbo_handler()` recycle RMIDs after occupancy falls below `resctrl_rmid_realloc_threshold`.
- `mon_event_count()` and helpers perform event reads and aggregate child monitor groups.
- `mbm_handle_overflow()` periodically updates MBM counters and drives MBA software-controller feedback.
- `mon_event_all[]`, `resctrl_enable_mon_event()`, and event filter/assignment callbacks define supported monitor events and user-visible configuration.

## Control Flow
On mount, `setup_rmid_lru_list()` creates an indexed table of RMID entries and places all but the reserved default RMID on the free LRU. Group creation calls `alloc_rmid()`, while group deletion calls `free_rmid()`. If LLC occupancy monitoring is enabled, freed RMIDs go into limbo; each L3 monitor domain marks the RMID index busy and schedules `cqm_handle_limbo()`. The limbo worker calls `__check_limbo()` to read occupancy and returns entries to the free LRU when all domains are clean or when forced during domain offline.

Event reads are driven by `mon_event_count()`, which dispatches to L3 or package-monitor paths and aggregates child monitor groups for control groups. MBM overflow work walks all groups and child groups, updates total/local MBM counters, derives per-second bandwidth, and optionally adjusts MBA throttling in `update_mba_bw()`.

Assignable counter mode is controlled by `resctrl_mbm_assign_mode_write()`. When enabled, BMEC config files are hidden, event default filters are initialized, counters and non-architectural RMID state are reset, and new groups may auto-assign total/local MBM counters. `mbm_L3_assignments_write()` lets users enable or unassign per-event/per-domain counters for a group.

## Dependencies
The file depends on architecture hooks for RMID index encoding/decoding, counter reads, counter reset/configuration, event enablement, and monitor context allocation. It depends on `rdtgroup.c` for global group lists, locking, file visibility changes, and CLOSID allocation state. It uses `monitor_trace.h` for `mon_llc_occupancy_limbo` tracepoints and `internal.h` for shared monitor structures.

## Integration Points
`rdtgroup.c` calls monitor init/exit during resctrl init and domain online/offline paths. Group creation/removal calls `alloc_rmid()`, `free_rmid()`, `rdtgroup_assign_cntrs()`, and `rdtgroup_unassign_cntrs()`. `ctrlmondata.c` calls `mon_event_count()` through `mon_event_read()` to serve monitor-data files. Info and group files in `res_common_files` bind event filter, assignment mode, and assignment state show/write callbacks from this file.

## Risks
RMID reuse is sensitive to stale occupancy: forced cleanup on domain offline can avoid leaks but may lose exact dirty tracking. Assignable counter updates may partially assign domains if counters run out, and the code deliberately exposes this as user-manageable state rather than failing group creation. MBM bandwidth math assumes periodic one-second overflow handling. CPU hotplug and nohz_full CPU movement require delayed work rescheduling to avoid running on invalid or undesirable CPUs.

## Test and Build Signals
Build signals include configurations with and without `CONFIG_RESCTRL_RMID_DEPENDS_ON_CLOSID`, assignable MBM counters, configurable MBM events, and monitor-capable resources. Runtime checks include creating/removing monitor groups without RMID leaks, reading `llc_occupancy` and MBM files, changing `max_threshold_occupancy`, toggling `mbm_assign_mode`, assigning/unassigning `mbm_L3_assignments`, checking trace output for limbo occupancy, and CPU/domain hotplug while overflow and limbo work are active.
