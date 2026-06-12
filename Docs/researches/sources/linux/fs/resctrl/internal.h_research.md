# Research: sources/linux/fs/resctrl/internal.h

## Purpose
This header defines the private resctrl filesystem interface shared by the resctrl implementation files. It collects core data structures, file type flags, group modes, monitor event state, and internal function prototypes used by allocation, monitoring, pseudo-locking, and kernfs management.

## Important APIs and Data Structures
- `cpumask_any_housekeeping()` selects an online CPU from a mask while preferring CPUs outside nohz_full.
- `struct rdt_fs_context` stores mount options for CDP, MBA MBps software control, and debug visibility.
- `struct mon_evt`, `struct mon_data`, and `struct rmid_read` describe monitor event metadata, kernfs private monitor-file state, and per-read state passed to CPU callbacks.
- `enum rdt_group_type` distinguishes control/monitor groups from monitor-only child groups.
- `enum rdtgrp_mode` defines shareable, exclusive, pseudo-lock setup, and pseudo-locked group states.
- `struct mongroup` and `struct rdtgroup` are the central runtime structures for resctrl groups.
- `struct rftype` describes kernfs files, their visibility flags, and their show/write callbacks.
- Function prototypes connect `ctrlmondata.c`, `monitor.c`, `pseudo_lock.c`, and `rdtgroup.c`.

## Control Flow
The header itself has no runtime control flow, but it establishes how the implementation files call each other. `rdtgroup.c` owns the global lists, locking, and kernfs registration. `ctrlmondata.c` uses the parsing, staged-config, monitor read, and I/O allocation prototypes. `monitor.c` owns RMID and MBM event operations. `pseudo_lock.c` is conditionally compiled through `CONFIG_RESCTRL_FS_PSEUDO_LOCK`; when disabled, inline stubs return unsupported or no-op values.

## Dependencies
The header includes Linux resctrl, kernfs, fs context, and tick/nohz headers. It depends on public resctrl structures such as `struct rdt_resource`, `struct rdt_ctrl_domain`, `struct rdt_l3_mon_domain`, `struct resctrl_schema`, and event IDs. Several declarations assume global locking by `rdtgroup_mutex` and CPU hotplug protection via `cpus_read_lock()`.

## Integration Points
Every listed resctrl source file includes this header. `res_common_files` in `rdtgroup.c` uses `struct rftype` and `RFTYPE_*` flags to bind callback prototypes to files. Monitor directory creation stores `struct mon_data` in kernfs `priv`, later consumed by `rdtgroup_mondata_show()`. Pseudo-locking integrates through the conditional function set so other files can call pseudo-lock checks regardless of build config.

## Risks
Because this is a private cross-file ABI, field changes in `struct rdtgroup`, `struct mon_evt`, or `struct rmid_read` affect several implementation files. Locking assumptions are not enforced by types; callers must hold `rdtgroup_mutex` or CPU hotplug locks where documented. Stubbed pseudo-lock functions alter behavior at compile time, so code paths must treat `-EOPNOTSUPP` and false overlap results correctly.

## Test and Build Signals
Compile-time signals include successful builds with and without `CONFIG_RESCTRL_FS_PSEUDO_LOCK`, and with monitor or allocation support absent in architecture code. Runtime signals include stable file creation from `RFTYPE_*` flags, correct monitor event display through `for_each_mon_event`, and no lockdep complaints around `rdt_kn_name()`, `rdtgroup_kn_lock_live()`, and CPU selection.
