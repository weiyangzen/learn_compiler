# Research: sources/linux/fs/xfs/xfs_sysctl.h

## Purpose
`xfs_sysctl.h` defines the tunable parameter containers and global debug/runtime knobs used by XFS sysctl and sysfs code. It also declares sysctl registration hooks with stubs for kernels built without sysctl support.

## Important APIs/Data Structures
- `xfs_sysctl_val_t`: min/current/max tuple for integer tunables.
- `xfs_param_t`: collection of tunable XFS parameters such as panic mask, error level, sync timers, inherited inode flags, rotorstep, filestream timeout, and blockgc timer.
- Sysctl numeric enum values for legacy/proc sysctl identifiers.
- `struct xfs_globals`: global debug and behavior knobs including debug-only parallel workqueue thread limit and LARP, btree bulk-load slack values, log recovery delay, mount delay, assert behavior, and always-COW mode.
- `xfs_sysctl_register` / `xfs_sysctl_unregister` declarations or no-op stubs.

## Control Flow
The header itself has no runtime flow. `xfs_sysctl.c` exposes fields from `xfs_params` through sysctl. `xfs_sysfs.c` exposes several fields from `xfs_globals` through debug sysfs attributes. `xfs_super.c` reads `xfs_globals.mount_delay` during mount and `xfs_globals.always_cow` during reflink mount setup.

## Dependencies
The file depends on `<linux/sysctl.h>` and Kconfig symbol `CONFIG_SYSCTL`. Debug-only members depend on `DEBUG`. The externally declared `xfs_params` and `xfs_globals` must be defined elsewhere in XFS.

## Integration Points
Sysctl registration integrates with module init/exit in `xfs_super.c`. Runtime access integrates with `/proc/sys/fs/xfs` for `xfs_params` and debug sysfs for `xfs_globals`. Mount, logging, btree bulk load, assertions, and workqueue code consume these globals to alter behavior.

## Risks
Global tunables are process-wide, so writes affect all mounted XFS filesystems. Debug-only fields change struct layout across build configurations, so users must keep conditional accesses guarded. Stubs make sysctl-disabled builds compile but remove `/proc/sys/fs/xfs` runtime controls.

## Test/Build Signals
Compile with `CONFIG_SYSCTL` enabled and disabled, and with `DEBUG` enabled and disabled. Runtime validation includes observing sysctl registration, changing inherited flag defaults, exercising debug sysfs globals, and verifying mount delay or always-COW effects only when the corresponding build/runtime paths are active.
