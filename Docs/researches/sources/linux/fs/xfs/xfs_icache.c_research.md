# Research: sources/linux/fs/xfs/xfs_icache.c

## Purpose
`xfs_icache.c` manages XFS in-core inode allocation, lookup, recycling, reclaim, speculative block garbage collection, deferred inode inactivation, and inode-cache shrinker integration. It coordinates the per-AG inode radix trees, tag propagation into per-AG marks, VFS inode references, and background workqueues.

## Important APIs/Data Structures
- Public APIs include `xfs_inode_alloc`, `xfs_inode_free`, `xfs_iget`, `xfs_trans_metafile_iget`, `xfs_metafile_iget`, reclaim functions, blockgc functions, inodegc functions, and `xfs_inode_mark_reclaimable`.
- `XFS_ICI_RECLAIM_TAG` marks reclaimable inodes; `XFS_ICI_BLOCKGC_TAG` marks inodes with post-EOF or COW preallocation cleanup.
- `enum xfs_icwalk_goal` selects blockgc or reclaim scanning.
- `struct xfs_icwalk` provides scan filters for uid/gid/project/min size/sync/limit modes.
- Per-AG structures provide `pag_ici_root`, `pag_ici_lock`, `pag_ici_reclaimable`, cursor state, and blockgc work.

## Control Flow
- `xfs_inode_alloc` creates and initializes an XFS/VFS inode object; `xfs_inode_free` marks it reclaimed and RCU-frees forks/log items.
- `xfs_iget` validates the inode number, looks in the per-AG radix tree under RCU, handles cache hits including recycled `IRECLAIMABLE` inodes, or reads/initializes disk state on cache miss and inserts the inode.
- Reclaim marks are set by `xfs_inodegc_set_reclaimable`; `xfs_reclaim_worker` and shrinker paths walk tagged inodes, grab eligible reclaim candidates, flush only clean/unpinned inodes, remove them from radix trees, and RCU-free them.
- Blockgc tags are set/cleared by EOF/COW tag helpers; workers walk tagged inodes, grab live inodes, free EOF blocks and COW blocks under appropriate IO/MMAP locks, and reschedule while tags remain.
- Inodegc queues inodes needing inactivation on per-cpu lockless lists, runs `xfs_inactive`, converts them to reclaimable, and is accelerated by low space, quota pressure, backlog, explicit flushes, and a phony shrinker.

## Dependencies
- Heavy dependencies on XFS inode, transaction, quota, reflink, allocation group, log, health, directory, and metafile helpers.
- Uses Linux VFS inode lifecycle, radix tree tags, xarray group marks, RCU, workqueues, shrinkers, wait/delay helpers, lockless lists, and memory reclaim `NOFS` context.
- Uses per-mount workqueues and state flags controlling blockgc and inodegc enablement.

## Integration Points
- `xfs_inode.h` exposes the public entry points and state flags consumed here.
- VFS inode eviction/drop paths call `xfs_inode_mark_reclaimable`.
- Allocation and lookup paths enter via `xfs_iget`, including regular metadata operations and recovery/metafile lookups.
- Space pressure paths call `xfs_blockgc_free_space`, `xfs_blockgc_free_dquots`, or `xfs_blockgc_flush_all`.
- Mount/unmount controls start/stop inodegc and blockgc and register the shrinker.

## Risks
- RCU radix-tree lookups intentionally see stale or recycling objects; checks on `i_ino`, `XFS_INEW`, `XFS_IRECLAIM`, `XFS_INACTIVATING`, and VFS references are critical.
- Reclaim avoids I/O and dirty/pinned inodes unless shutdown makes aborts safe; changing that can deadlock reclaim or corrupt log tail state.
- Inodegc can run transactions, so callers avoid blocking in `PF_MEMALLOC_NOFS` contexts and use careful queue/flush heuristics.
- Blockgc must not free COW staging extents while dirty pages, writeback, or direct I/O still depend on them.
- Per-AG tag propagation must stay synchronized with inode flags or scans can miss work or spin on empty tags.

## Test/Build Signals
- Build signals include radix tree, shrinker, workqueue, quota, reflink, and per-AG API availability.
- Runtime coverage should exercise cache hit/miss/recycle paths, `XFS_IGET_INCORE`, `XFS_IGET_NORETRY`, unlinked inode reloads, reclaim under shutdown, blockgc under quota pressure, and inodegc start/stop races.
- Useful signals include XFS inode statistics, tracepoints for iget/reclaim/blockgc/inodegc, shrinker callbacks, and absence of lockdep/RCU warnings.
