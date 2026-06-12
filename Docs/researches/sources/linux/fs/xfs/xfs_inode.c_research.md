# Research: sources/linux/fs/xfs/xfs_inode.c

## Purpose
`xfs_inode.c` implements core XFS inode operations: inode locking, namespace changes, creation, linking, removal, rename, truncate/inactivation/free, unlinked-list reload, inode flushing helpers, layout breaking, and utility queries. It is the main inode operation layer between VFS-facing code, XFS transactions, allocation, directory updates, quota, reflink, and logging.

## Important APIs/Data Structures
- `xfs_inode_cache` is the slab cache for `struct xfs_inode`.
- Locking APIs include `xfs_ilock`, `xfs_ilock_nowait`, `xfs_iunlock`, `xfs_ilock_demote`, `xfs_assert_ilocked`, `xfs_lock_inodes`, and `xfs_lock_two_inodes`.
- Namespace APIs include `xfs_lookup`, `xfs_create`, `xfs_create_tmpfile`, `xfs_link`, `xfs_remove`, and `xfs_rename`.
- Lifecycle APIs include `xfs_icreate`, `xfs_icreate_dqalloc`, `xfs_inactive`, `xfs_inode_needs_inactive`, `xfs_ifree`, `xfs_irele`, and `xfs_log_force_inode`.
- Utility APIs include unlinked-list reload helpers, fork-zap checks, block accounting, layout breaking, allocation unit size, and always-COW detection.

## Control Flow
- Lock helpers enforce ordering across VFS `i_rwsem` (IOLOCK), mapping `invalidate_lock` (MMAPLOCK), and XFS `i_lock` (ILOCK), with lockdep subclass support for multi-inode operations.
- Create/tmpfile allocates dquots, reserves a transaction, allocates an inode via `xfs_dialloc`/`xfs_icreate`, updates directory or unlinked state, attaches quotas, commits, and returns the locked/unlocked inode as appropriate.
- Link/remove/rename attach quotas, prepare parent-pointer updates, reserve transactions, lock involved inodes in stable order, update directories/link counts/unlinked lists, commit, and clean up parent args.
- Inactivation decides whether to free COW blocks, EOF blocks, file data, attributes, and finally the inode; unlinked regular files are truncated before `xfs_ifree`.
- `xfs_ifree` uninitializes the inode, clears deleted-inode owner logging, and if the cluster becomes free, marks all cached inodes in the cluster stale and invalidates the inode buffer.
- Flush helpers `xfs_iflush` and `xfs_iflush_cluster` verify and copy in-core inode state to disk buffers, coordinate with inode log items, and shut down on corruption.

## Dependencies
- Depends broadly on XFS directory, attribute, bmap, quota, transaction, log, buffer item, inode item, iunlink item, allocation, reflink, parent pointer, health, pNFS, symlink, and metafile helpers.
- Depends on Linux VFS inode locking, leases/layout breaking, DAX, filemap invalidate locking, timestamps, and device encoding.
- Uses per-AG structures and AGI/AGF lock ordering rules heavily for inode allocation/free and rename/remove.

## Integration Points
- Called by higher VFS operation layers to perform filesystem mutations.
- Works with `xfs_icache.c` for iget/release/inodegc, `xfs_inode_item.c` for logging/flushing, `xfs_icreate_item.c` for inode chunk creation, and directory/parent-pointer code for namespace updates.
- Health integration marks sick AGs or filesystem metadata when corruption is detected.
- Quota integration attaches, reserves, charges, detaches, and frees dquot state around inode mutations.

## Risks
- Lock ordering is central: IOLOCK before MMAPLOCK before ILOCK; AGI before AGF in removal/free paths; sorted inode order for rename. Violations can deadlock.
- Error paths after creating an inode must finish VFS inode setup before releasing to avoid recursive inactivation transactions and deadlocks.
- Inode cluster freeing cannot skip cached inodes; stale marking and buffer attachment coordinate with flush completion and reclaim.
- Reservationless directory operations are allowed only where rollback is possible; parent pointers disallow some quotaless/reservationless fallbacks.
- `xfs_iflush` corruption checks shut down the filesystem to avoid writing invalid inode state.

## Test/Build Signals
- Build signals span many XFS subsystems; missing prototypes or flag drift surface quickly here.
- Runtime coverage should include create/tmpfile/link/remove/rename variants, whiteout/exchange rename, project quota restrictions, unlinked inode recovery, inactive truncate/free, stale cluster freeing, DAX/layout break paths, and forced flush corruption tags.
- Lockdep, KASAN/UAF, RCU warnings, XFS tracepoints, and shutdown reasons are important signals for this file.
