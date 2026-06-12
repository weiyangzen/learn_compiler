# Research: sources/linux/fs/resctrl/pseudo_lock.c

## Purpose
This file implements cache pseudo-locking support for resctrl. It lets a control group reserve a CAT-defined cache region, fill and lock kernel memory into that region, expose the locked memory through a character device, and provide debugfs latency/residency measurements.

## Important APIs and Data Structures
- `pseudo_lock_major` and `pseudo_lock_minor_avail` manage the character-device namespace.
- `pseudo_lock_class` creates `/dev/pseudo_lock/<group-name>` device nodes with restrictive permissions.
- `struct pseudo_lock_pm_req` records per-CPU PM QoS latency requests used to avoid deep C-states.
- `struct pseudo_lock_region` is allocated in `pseudo_lock_init()` and referenced through `rdtgroup->plr`.
- `rdtgroup_locksetup_enter()` and `rdtgroup_locksetup_exit()` transition groups into and out of pseudo-lock setup mode.
- `rdtgroup_pseudo_lock_create()` performs the actual allocation, locking thread launch, debugfs/device creation, and mode transition to `RDT_MODE_PSEUDO_LOCKED`.
- `pseudo_lock_dev_mmap_prepare()` maps the locked kernel memory to user space under strict affinity and shared-mapping checks.

## Control Flow
The mode write path in `rdtgroup.c` calls `rdtgroup_locksetup_enter()` when a group enters `pseudo-locksetup`. This function rejects the default group, CDP-enabled systems, unsupported prefetch-control platforms, existing monitor/task/CPU assignments, and then restricts user-accessible files. It allocates a `pseudo_lock_region` and frees the group RMID because pseudo-locked groups are not monitored.

After the user writes a valid schemata, `ctrlmondata.c` records the selected schema/domain/CBM into `rdtgrp->plr` and calls `rdtgroup_pseudo_lock_create()`. Creation calculates region size and cache line size, allocates contiguous memory, constrains C-states, starts an architecture locking thread on a CPU in the target domain, obtains a minor, temporarily drops `rdtgroup_mutex` to create debugfs and device entries, then revalidates deletion state. On success it switches the group to `RDT_MODE_PSEUDO_LOCKED`, frees the CLOSID, and restores CPU files read-only.

Opening the device finds the group by minor and increments `waitcount`. `mmap_prepare` verifies the domain is still online, current task affinity is a subset of the cache-domain CPU mask, the mapping is shared, offset/size fit, then remaps the physical pages backing `plr->kmem`.

## Dependencies
Pseudo-locking depends on resctrl group state, CLOSID/RMID helpers, CAT CBM sizing from `rdtgroup_cbm_to_size()`, architecture callbacks for pseudo-locking and measurements, PM QoS APIs, debugfs, character-device registration, kernfs names, CPU hotplug protection, and mmap infrastructure.

## Integration Points
`internal.h` exposes pseudo-lock functions only when `CONFIG_RESCTRL_FS_PSEUDO_LOCK` is enabled. `ctrlmondata.c` calls overlap checks and creation during schemata parsing. `rdtgroup.c` calls setup enter/exit from mode writes and removes pseudo-lock regions during group deletion or teardown. User space sees the feature through `mode`, `schemata`, `/dev/pseudo_lock/<group>`, and optional debugfs measurement files.

## Risks
The feature is highly stateful and crosses kernfs, device, debugfs, CPU affinity, and power-management boundaries. Creation deliberately drops `rdtgroup_mutex` around device/debugfs creation, so it must recheck `RDT_DELETED`. Interrupted locking threads are called out as a risk because they may later dereference a cleared region. Permissions are a user signal, not a hard security boundary, so core checks still enforce mode restrictions. Mapping requires correct task affinity; otherwise user access can disturb the locked cache region.

## Test and Build Signals
Build signals include `CONFIG_RESCTRL_FS_PSEUDO_LOCK` enabled and architecture support for prefetch disable bits and pseudo-lock functions. Runtime tests should cover entering/exiting `pseudo-locksetup`, rejecting default/CDP/assigned groups, creating a locked region from schemata, verifying the device node and debugfs measurement file, mapping only with valid shared mappings and CPU affinity, removing groups in setup and locked modes, and CPU/domain offline handling.
