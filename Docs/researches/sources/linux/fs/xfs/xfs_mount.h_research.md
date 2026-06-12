# Research: sources/linux/fs/xfs/xfs_mount.h

## Purpose
`xfs_mount.h` defines the central in-core XFS mount structure, feature and operational-state helpers, shutdown flags, free-space counter APIs, and mount/unmount function declarations. It is the primary contract between mount management and the rest of XFS.

## Important APIs/Data Structures
Major structures include `struct xfs_error_cfg`, `struct xfs_inodegc`, `struct xfs_groups`, `struct xfs_freecounter`, and `struct xfs_mount`. `struct xfs_mount` holds the incore superblock, VFS superblock, log, root/metadir/RT inodes, device targets, workqueues, geometry, feature bits, opstate bits, counters, per-AG/RTG group arrays, sysfs/debugfs objects, quota, health, growfs, zone, and delayed-allocation state. The header defines `XFS_FEAT_*` bits, generated `xfs_has_*` and `xfs_add_*` helpers, opstate generated helpers, `xfs_should_warn`, shutdown flags, low-space constants, and free-counter inline helpers.

## Control Flow
Most control flow is inline state query/update. Feature helpers test or add bits in `m_features` and sometimes update the incore superblock version. Opstate helpers use atomic bit operations to set, clear, and test lifecycle state such as shutdown, readonly, inodegc, blockgc, logged xattrs, and zonegc. Free-counter helpers read, compare, set, decrement, and add to percpu counters while hiding reserve-pool behavior in `xfs_mount.c`.

## Dependencies
The header depends on many forward-declared XFS types and structures from platform, superblock, quota, buffer, workqueue, xarray, percpu counter, hooks, and health infrastructure. It declares functions implemented by `xfs_mount.c` and used by log recovery, DAX failure, pNFS, allocation, quota, and background GC code.

## Integration Points
Every file in this work item either includes or depends indirectly on this header. Recovery uses shutdown and feature helpers; pNFS uses `m_generation` and device/feature state; DAX failure uses device targets and group lookup helpers; messages use opstate warning bits for experimental features; MRU filestream state is anchored in `m_filestream`.

## Risks
`struct xfs_mount` is broad and split into read-mostly and frequently written fields for cache locality, so casual field movement can have performance impact. Feature helpers combine mount options and on-disk superblock features; confusing the two can change persistent state unexpectedly. Opstate helpers must be used atomically. Free-space counters include reserved and unavailable blocks, so direct percpu counter access can misreport ENOSPC behavior.

## Test/Build Signals
Build signals include feature helper generation, config-dependent quota helpers, and users compiling against `struct xfs_mount`. Runtime signals include correct mount feature detection, opstate transitions during mount/unmount/shutdown, accurate free counter reserve behavior, and mount lifecycle functions linking against `xfs_mount.c`.
