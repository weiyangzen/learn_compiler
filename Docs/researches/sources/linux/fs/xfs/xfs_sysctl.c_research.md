# Research: sources/linux/fs/xfs/xfs_sysctl.c

## Purpose
`xfs_sysctl.c` registers `/proc/sys/fs/xfs` sysctl tunables for XFS parameters. It also implements specialized handlers for clearing statistics and maintaining the panic mask semantics used by debug builds.

## Important APIs/Data Structures
- `xfs_table_header`: saved sysctl registration handle.
- `xfs_table[]`: static sysctl table mapping names to fields in `xfs_params`.
- `xfs_stats_clear_proc_handler`: writes to `stats_clear` clear global XFS stats and reset the knob.
- `xfs_panic_mask_proc_handler`: writes to `panic_mask` update `xfs_panic_mask` and force debug panic bits when `DEBUG` is enabled.
- `xfs_deprecated_dointvec_minmax`: deprecated warning wrapper around `proc_dointvec_minmax`, currently defined but not used by entries in this file.
- `xfs_sysctl_register` / `xfs_sysctl_unregister`: lifecycle hooks for module init and exit.

## Control Flow
Registration calls `register_sysctl("fs/xfs", xfs_table)` and stores the returned header. Unregistration passes that header to `unregister_sysctl_table`. Standard tunables use `proc_dointvec_minmax` with min/max fields from `xfs_params`. Writing `stats_clear` first runs the generic min/max parser and, if the value is nonzero, clears `xfsstats.xs_stats` and resets the visible value to zero. Writing `panic_mask` updates the global mask after parsing.

## Dependencies
The file depends on Linux sysctl/proc handlers, `CONFIG_PROC_FS` for the specialized proc handlers, and XFS globals from `xfs_error.h` and `xfs_params`. It calls `xfs_stats_clearall` and accesses the global `xfsstats` object declared through XFS stats headers included by the platform header chain.

## Integration Points
`xfs_super.c` calls `xfs_sysctl_register` during module initialization after procfs setup and calls `xfs_sysctl_unregister` during teardown. `xfs_sysctl.h` declares the functions and provides stubs when `CONFIG_SYSCTL` is disabled. Runtime consumers read and write `/proc/sys/fs/xfs/*`.

## Risks
The specialized handlers are only compiled under `CONFIG_PROC_FS`, but the sysctl table references them through conditional table entries and handlers; configuration mismatches would be build failures. Sysctl values directly alter global behavior such as inherited inode flags and panic policy, so min/max bounds in `xfs_params` are the main guardrails. Clearing stats affects global accounting while per-mount stats are cleared separately through sysfs.

## Test/Build Signals
Build coverage should include `CONFIG_SYSCTL` on/off, `CONFIG_PROC_FS` on/off, and `DEBUG` on/off. Runtime signals include registering `/proc/sys/fs/xfs`, reading and writing min/max-bounded tunables, writing `stats_clear=1` and observing global stats reset, and verifying debug panic mask bits are forced in debug builds.
