# Research: sources/linux/fs/resctrl/rdtgroup.c

## Purpose
This file is the main resctrl filesystem implementation. It registers the `resctrl` kernfs filesystem, creates and removes control/monitor groups, manages CLOSID allocation, owns global group state and locking, wires kernfs files to callbacks, handles mount options, creates monitor-data directories, and coordinates CPU/domain hotplug and teardown.

## Important APIs and Data Structures
- Global state includes `rdtgroup_mutex`, `rdtgroup_default`, `rdt_all_groups`, `resctrl_schema_all`, `resctrl_mounted`, and kernfs nodes for `info`, `mon_groups`, and `mon_data`.
- `last_cmd_status` stores user-facing failure text exposed through `last_cmd_status`.
- CLOSID helpers include `closid_init()`, `closid_alloc()`, `closid_free()`, `closid_allocated()`, and `closid_alloc_fixed()`.
- `res_common_files[]` is the central file table mapping file names, permissions, flags, show callbacks, and write callbacks.
- `rdtgroup_kn_lock_live()` and `rdtgroup_kn_unlock()` protect kernfs callbacks while handling deletion and active-reference breaking.
- Mount lifecycle functions include `rdt_init_fs_context()`, `rdt_get_tree()`, `rdt_kill_sb()`, `resctrl_init()`, and `resctrl_exit()`.
- Group operations include `rdtgroup_mkdir()`, `rdtgroup_rmdir()`, and `rdtgroup_rename()`.

## Control Flow
Initialization begins in `resctrl_init()`, which initializes status buffering and the default group, configures feature-specific file flags, initializes L3 monitoring resources, creates the sysfs mount point, registers the filesystem, and creates the debugfs root. A mount calls `rdt_get_tree()`: it prevents multiple mounts, initializes RMID and kernfs root state, applies mount options for CDP/MBA MBps/debug, builds schemata entries, initializes CLOSID allocation, attaches base files, creates `info`, optional monitor directories, pseudo-lock support, and finally enables architecture allocation/monitoring.

Group creation goes through `rdtgroup_mkdir()`. Root-level mkdir creates a control+monitor group when allocation is available: it prepares kernfs state, allocates a CLOSID, allocates an RMID and monitor files if needed, initializes allocation schemata through `rdtgroup_init_alloc()`, adds the group to `rdt_all_groups`, and creates its `mon_groups` directory. Mmkdir under a `mon_groups` directory creates a monitor-only group that inherits the parent CLOSID and receives its own RMID.

CPU and task assignment writes update per-task and per-CPU CLOSID/RMID state through architecture helpers and immediate CPU callbacks when needed. Removal paths move tasks and CPUs back to parent/default groups, unassign counters, free RMIDs/CLOSIDs, remove kernfs nodes, and defer freeing groups with active users through `waitcount` and `RDT_DELETED`. Unmount resets architecture controls, removes all subgroups and monitor private state, releases pseudo-lock support, destroys schema/CLOSID state, disables arch features, and kills kernfs.

## Dependencies
This file depends on kernfs, fs_context, sysfs mount points, debugfs, scheduler/task iteration, CPU hotplug locking, and architecture resctrl hooks. It calls into `ctrlmondata.c` for schemata/monitor-data/I/O allocation callbacks, `monitor.c` for RMID and counter assignment lifecycle, and `pseudo_lock.c` for pseudo-lock setup/removal. It also depends on public resource/domain data from `linux/resctrl.h`.

## Integration Points
The `res_common_files` table is the integration hub for user-visible resctrl files. `resctrl_schema_all` is consumed by schemata parsing and display. Monitor directory creation stores `struct mon_data` private objects later read by `rdtgroup_mondata_show()`. Domain online/offline callbacks create or remove monitor-data directories and schedule/cancel monitor work. Mount options control CDP, MBA software controller mode, and debug file visibility. `/proc/<pid>/resctrl` integration is provided when `CONFIG_PROC_CPU_RESCTRL` is enabled.

## Risks
This file coordinates many lifetimes: kernfs active refs, group deletion, CPU hotplug, tasks, RMID/CLOSID allocation, delayed work, and pseudo-lock devices. Lock ordering is critical; several comments document avoiding deadlocks with debugfs and mmap locks. Group removal must correctly migrate tasks/CPUs and free child monitor groups without leaking RMIDs or CLOSIDs. Mount failure paths must unwind partial setup in the correct order. Schemata initialization must avoid overlap with exclusive and pseudo-locked regions while still providing usable defaults.

## Test and Build Signals
Build signals include combinations of allocation-only, monitoring-only, CDP, MBA MBps, debug, pseudo-lock, assignable counters, and proc support. Runtime tests should mount/unmount once-only, create/remove/rename control and monitor groups, write tasks and CPU masks, exercise `mode`, `schemata`, `size`, `info/*`, and monitor files, test mount options `cdp`, `cdpl2`, `mba_MBps`, and `debug`, hotplug CPUs/domains, and verify cleanup after failed mkdir/mount paths.
