# Research: sources/linux/fs/xfs/xfs_stats.c

## Purpose
`xfs_stats.c` implements formatting, clearing, and legacy procfs exposure for XFS runtime statistics. It bridges the global/per-mount per-CPU `struct xfsstats` counters to sysfs and procfs readers, preserving compatibility with older `/proc/fs/xfs/*` quota and stats paths.

## Important APIs/Data Structures
- `struct xstats xfsstats`: global statistics container used by the rest of XFS.
- `counter_val(stats, idx)`: sums a 32-bit counter index across all possible CPUs.
- `xfs_stats_format(stats, buf)`: emits grouped counter lines and extra 64-bit precision counters into a buffer.
- `xfs_stats_clearall(stats)`: zeroes per-CPU counters while preserving stateful active and metadata inode counts.
- `xfs_init_procfs()` / `xfs_cleanup_procfs()`: create and remove legacy procfs entries when `CONFIG_PROC_FS` is enabled.
- Quota procfs show helpers under `CONFIG_XFS_QUOTA`: `xqm_proc_show` and `xqmstat_proc_show`.

## Control Flow
Stats formatting walks a static `xstats[]` descriptor table whose endpoints are generated with `xfsstats_offset`. For each group it prints the group name followed by each counter from the previous endpoint to the current endpoint. After the 32-bit grouped counters, it separately sums 64-bit counters across CPUs for byte counts, deferred relogs, and zoned GC bytes.

Clearing stats iterates possible CPUs, saves `xs_inodes_active` and `xs_inodes_meta`, zeroes that CPU's entire stats block, and restores those stateful counters. Procfs initialization creates `/proc/fs/xfs`, symlinks `/proc/fs/xfs/stat` to `/sys/fs/xfs/stats/stats`, and optionally adds quota compatibility files.

## Dependencies
This file depends on per-CPU primitives, procfs and seq_file helpers, `scnprintf`, and the counter layout from `xfs_stats.h`. It also depends on XFS logging helpers such as `xfs_notice`, quota configuration symbols, and `IS_ENABLED(CONFIG_XFS_RT)` for legacy quota labeling.

## Integration Points
The sysfs layer calls `xfs_stats_format` and `xfs_stats_clearall` through the stats kobject implementation in `xfs_sysfs.c`. Module initialization in `xfs_super.c` calls `xfs_init_procfs`, and exit calls `xfs_cleanup_procfs`. Counter update macros in `xfs_stats.h` feed the global `xfsstats` object and per-mount stats objects formatted here.

## Risks
The formatter assumes the order and offsets in `struct __xfsstats` match the static descriptor table; inserting counters in the middle can corrupt the userspace-visible layout. `PATH_MAX - len` bounds the output, so adding too many counters risks truncation unless buffer sizing is reconsidered. Clearing counters without preserving stateful fields would misreport live inode state, which is why the active and metadata inode counters are saved explicitly.

## Test/Build Signals
Build coverage depends on `CONFIG_PROC_FS`, `CONFIG_XFS_QUOTA`, `CONFIG_XFS_RT`, and `DEBUG` combinations. Runtime signals include reading `/sys/fs/xfs/stats/stats`, writing the sysfs stats clear attribute, checking the `/proc/fs/xfs/stat` symlink, and validating legacy quota procfs files when quota support is enabled.
