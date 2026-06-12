# Research: sources/linux/fs/ocfs2/move_extents.c

## Purpose
Implements the OCFS2 move-extents ioctl used for manual extent relocation and automatic defragmentation of regular files, including data copying, extent-tree replacement, refcount handling, allocator updates, and userspace progress reporting.

## Important APIs/data structures
- `struct ocfs2_move_extents_context` carries inode/file, mode flags, credits, new physical position, moved clusters, refcount location, userspace range, extent tree, metadata/data allocation contexts, and delayed dealloc context.
- `ocfs2_ioctl_move_extents()` validates userspace arguments and mount write access, then invokes movement.
- `ocfs2_move_extents()` takes file, cluster, inode, and allocation locks and updates ctime.
- `__ocfs2_move_extents_range()` iterates clusters in the requested byte range and dispatches defrag or goal-based movement.
- `ocfs2_defrag_extent()` allocates a new extent through normal cluster reservation.
- `ocfs2_move_extent()` moves data to a user-selected physical goal inside the global bitmap.
- `__ocfs2_move_extent()` copies clusters, replaces the extent record, handles refcount or truncate-log cleanup, and updates fsync transaction state.

## Control flow
The ioctl requires a writable regular file, rejects immutable/append-only files, clamps the range to i_size, defaults the defrag threshold to 1 MiB, validates flags, and either enables auto-defrag or validates and adjusts the physical goal. The main worker locks the inode mutex, OCFS2 rw lock, exclusive inode lock, and `ip_alloc_sem`, initializes the dinode extent tree, and scans cluster mappings in the requested range.

Auto-defrag skips holes and already-large extents, accumulates small extents up to the threshold, reserves metadata and data clusters, optionally allows partial defrag when allocation returns fewer clusters, copies pages to the new physical clusters, splits/replaces the extent, syncs writeback, invalidates extent cache, and records moved length. Goal-based movement validates the goal's group, probes nearby free bits within the threshold, locks the global bitmap, marks the new bits allocated, and frees or decrements refcounts for the old location.

After range movement, the code schedules truncate-log flush, runs delayed deallocations, and returns `me_moved_len`, `me_new_offset`, and completion flags to userspace even on partial failure.

## Dependencies
The file depends on Linux VFS, mount write, swap/writeback-related headers, userspace copy helpers, and OCFS2 ioctl structs. OCFS2 dependencies include allocation, localalloc rollback, address-space copy helpers, DLM locks, extent maps/trees, inode, journal, suballocator, uptodate cache, superblock, directory/sysfile lookup, buffer-head I/O, truncate log, and refcount tree logic.

## Integration points
`ioctl.c` dispatches `OCFS2_IOC_MOVE_EXT` here. The implementation reuses core allocation and extent-tree code, localalloc/global bitmap allocation contexts, refcount tree updates for reflinked extents, truncate-log append for old clusters, inode ctime journaling, and extent-cache invalidation.

## Risks
Lock ordering is complex: file rw lock, inode metadata lock, allocation semaphore, truncate-log inode, global bitmap inode, and refcount tree locks must align with allocator and truncate paths. Refcounted extents need extra credits and metadata reservations before replacement. Partial defrag can improve success rate but may leave a file differently fragmented than expected. Goal-based movement races with changing global bitmap state, so early validation is only best effort. Userspace receives partial progress, so callers must inspect returned fields and completion flags.

## Test/build signals
Build requires OCFS2 move-extents ioctl definitions, extent tree split APIs, refcount helpers, localalloc helpers, and truncate-log functions. Runtime tests should cover invalid arguments, immutable/append rejection, auto-defrag with and without partial mode, manual goal movement, holes and inline-data files, reflinked extents, ENOSPC rollback, writeback-mode data integrity, extent-cache invalidation, and returned progress after failures.
