# Research: sources/linux/fs/xfs/xfs_qm.c

## Purpose
`xfs_qm.c` is the core XFS quota manager implementation. It creates and destroys quota state, manages dquot cache lifecycle, loads/creates quota inodes, runs quotacheck, mounts/unmounts quotas, attaches dquots to inodes, and supplies vnode-style helpers for create, rename, and ownership changes.

## Important APIs/Data Structures
- `xfs_qm_dquot_walk` scans a quota-type radix tree in batches while holding `qi_tree_lock`, supporting purge, flush, and other dquot-wide operations.
- `xfs_qm_dqpurge`, `xfs_qm_dqpurge_all`, `xfs_qm_dqfree_one`, and shrinker callbacks reclaim dquots from the radix trees/LRU.
- `xfs_qm_init_quotainfo` allocates `struct xfs_quotainfo`, initializes radix trees, LRU, shrinker, quota inodes, default limits, expiry bounds, and hooks.
- `xfs_qm_init_quotainos`, `xfs_qm_init_metadir_qinos`, `xfs_qm_qino_alloc`, and `xfs_qm_qino_load` manage quota inode discovery/creation for legacy and metadata-directory filesystems.
- `xfs_qm_quotacheck` resets all on-disk dquot counters, walks all inodes with `xfs_iwalk_threaded`, updates dquot usage, flushes dquots, and sets checked flags.
- `xfs_qm_dqattach_locked`, `xfs_qm_dqattach`, and `xfs_qm_dqdetach` attach/detach inode user/group/project dquots.
- `xfs_qm_vop_dqalloc`, `xfs_qm_vop_chown`, `xfs_qm_vop_rename_dqattach`, and `xfs_qm_vop_create_dqattach` support file create, rename, and ownership changes.

## Control Flow
Mount quota flow starts in `xfs_qm_mount_quotas`: reject unsupported realtime quota combinations, initialize quotainfo and quota inodes, run quotacheck if checked flags are absent, normalize checked flags for disabled quota types, and sync superblock quota flags. Quotacheck resets quota-file counters, walks all non-quota/non-metadir inodes, accounts inode/block/realtime usage to dquots, flushes dirty dquots, and either marks quotas healthy or disables quotas and resets superblock flags on error. Unmount flow detaches dquots from root/realtime metadata inodes, releases quota inodes, purges cached dquots, destroys the shrinker/LRU/locks, and clears `m_quotainfo`.

## Dependencies
This file depends on dquot cache and buffer helpers, transaction allocation/commit/cancel, inode walk and lookup, bmap reads, quota inode metadata helpers, superblock logging, realtime group handling, list LRU/shrinker infrastructure, health reporting, and metadir support.

## Integration Points
Mount code calls `xfs_qm_mount_quotas`, `xfs_qm_unmount_quotas`, and `xfs_qm_unmount`. VFS/inode operation paths call `xfs_qm_vop_*` and `xfs_qm_dqattach*`. Quota syscalls rely on `xfs_qm_qino_load` and dquot functions. Realtime metadata unmount paths coordinate through RT group inodes. Online repair can observe quota transaction hooks initialized in `xfs_quotainfo`.

## Risks
Dquot lifetime is complex: dquots can be referenced, dirty, pinned, on the LRU, in radix trees, attached to buffers, and in the AIL. Purge/reclaim must avoid freeing referenced or in-flight objects. Quotacheck deliberately updates buffers outside normal per-dquot transactions and must restart from scratch after crashes. Mount failure intentionally continues with quotas disabled, which can hide initialization errors unless health flags and warnings are checked. Legacy group/project shared quota inode handling has corruption checks around incompatible superblock fields.

## Test/Build Signals
Important signals include quota mount with and without existing quota inodes, metadir quota creation, forced quotacheck success/failure, dquot reclaim under memory pressure, unmount without dquot leaks, create/chown/rename quota accounting, realtime quota rejection without rtgroups or on zoned filesystems, and clean `XFS_SICK_FS_QUOTACHECK` health transitions.
