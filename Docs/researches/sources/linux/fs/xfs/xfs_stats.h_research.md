# Research: sources/linux/fs/xfs/xfs_stats.h

## Purpose
`xfs_stats.h` defines the XFS statistics layout, btree counter indexes, public stats APIs, and macros used throughout XFS to update global and per-mount counters. It is the contract that keeps in-kernel accounting and userspace stats formatting aligned.

## Important APIs/Data Structures
- `enum __XBTS_*`: fixed offsets for btree statistic operations such as lookup, compare, insert, split, and free.
- `struct __xfsstats`: ordered list of all exported XFS counters, including 32-bit grouped counters and 64-bit precision counters.
- `struct xfsstats`: union view of `struct __xfsstats` as named fields and a 32-bit indexable array.
- `xfsstats_offset(f)` and `XFS_STATS_CALC_INDEX(member)`: convert field offsets to 32-bit counter indexes.
- `XFS_STATS_INC`, `XFS_STATS_DEC`, `XFS_STATS_ADD`, and offset variants: update both global `xfsstats.xs_stats` and `mp->m_stats.xs_stats`.
- `xfs_init_procfs` / `xfs_cleanup_procfs`: real or stubbed declarations depending on `CONFIG_PROC_FS`.

## Control Flow
This header does not implement runtime flow, but it shapes stats flow across the filesystem. Call sites invoke the update macros with an `xfs_mount` and either a named counter or precomputed offset. The macros access the current CPU's global and mount-local per-CPU stats blocks and mutate both copies. Formatting and clearing are delegated to `xfs_stats.c`.

## Dependencies
The file depends on `<linux/percpu.h>`, `offsetof`, `current_cpu()`, and the XFS mount object containing `m_stats.xs_stats`. Conditional declarations depend on `CONFIG_PROC_FS`. The fixed struct layout is consumed by `xfs_stats.c` and by btree cursor code that stores base counter indexes.

## Integration Points
The global `xfsstats` object is allocated and registered with sysfs during `init_xfs_fs` in `xfs_super.c`. Per-mount stats are allocated during mount setup in `xfs_fs_fill_super`. `xfs_sysfs.c` exposes both global and per-mount stats through the same kobject type.

## Risks
The exported stats ABI is layout-sensitive. Reordering or removing fields can break userspace parsers and the formatter's group endpoints. The union array only sizes through `xs_qm_dquot`, so offset macros must be used with awareness of which counters are addressable as 32-bit array entries. `XFS_STATS_DEC_OFF` appears to reference array entries without decrementing them, which is either intentionally unused or a bug-prone macro if used expecting symmetry with the named decrement macro.

## Test/Build Signals
Compile signals include all configurations that include this header, especially quota, procfs, and btree code. Runtime validation should compare global stats with per-mount stats after representative filesystem operations and verify that btree counters increment at expected fixed offsets.
