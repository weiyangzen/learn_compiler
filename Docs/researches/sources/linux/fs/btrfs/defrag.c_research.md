# Research: sources/linux/fs/btrfs/defrag.c

## Purpose

`defrag.c` implements Btrfs defragmentation for both metadata leaves and file data extents. It maintains the auto-defrag inode queue, runs bounded auto-defrag passes, relocates B-tree leaves to improve disk locality, scans file extents for defrag candidates, prepares and dirties page-cache folios so writeback rewrites fragmented ranges, and supports optional forced compression or no-compression behavior during defrag.

## Important APIs/Data Structures

- `struct inode_defrag` records queued auto-defrag work by root objectid, inode number, transaction id threshold, and extent-size threshold.
- `btrfs_add_inode_defrag()` queues an inode for auto-defrag when the mount option and filesystem state allow it.
- `btrfs_run_defrag_inodes()` drains the queued rbtree of inode defrag work.
- `btrfs_cleanup_defrag_inodes()` frees all queued auto-defrag records.
- `btrfs_defrag_root()` defragments metadata leaves for a root in transactions until complete, canceled, or closing.
- `btrfs_defrag_file()` is the file-data defrag entry point used by ioctl and auto-defrag callers.
- `struct defrag_target_range` stores contiguous ranges selected for file-data defrag.
- `defrag_get_extent()` finds an original file extent map without inserting it into the inode extent map tree.
- `defrag_collect_targets()` scans extent maps and builds target ranges.
- `defrag_prepare_one_folio()` locks, maps, waits for ordered extents, and reads one folio before defrag.
- `defrag_one_locked_target()`, `defrag_one_range()`, and `defrag_one_cluster()` reserve delalloc space, set extent bits, dirty folios, and drive cluster-level work.

The file also initializes and destroys `btrfs_inode_defrag_cachep`.

## Control Flow

Auto-defrag begins with `btrfs_add_inode_defrag()`. It checks `AUTO_DEFRAG`, closing state, and the inode runtime flag, allocates an `inode_defrag`, fills root/inode/transid/threshold, and inserts it into `fs_info->defrag_inodes`. Duplicate queue entries lower the stored transid and threshold where appropriate. `btrfs_run_defrag_inodes()` increments the running counter, repeatedly picks the next rbtree entry, and calls `btrfs_run_defrag_inode()`. Each inode run looks up the root and inode, clears the inode defrag flag, builds a whole-file defrag range starting at the current offset, and repeatedly calls `btrfs_defrag_file()` in batches of 1024 sectors until finished or stopped.

Metadata defrag starts at `btrfs_defrag_root()`. It sets `BTRFS_ROOT_DEFRAG_RUNNING`, starts a transaction, calls `btrfs_defrag_leaves()`, ends the transaction, balances dirty metadata, and repeats on `-EAGAIN`. `btrfs_defrag_leaves()` uses `btrfs_search_forward()` and `btrfs_search_slot()` to find a level-1 parent and `btrfs_realloc_node()` to force-COW child leaves that are not physically close to neighbors. Progress is stored in `root->defrag_progress` and bounded by `root->defrag_max`.

File defrag starts at `btrfs_defrag_file()`. It validates range and compression options, aligns offsets to sectors, updates writeback start, then processes 256 KiB clusters. Each cluster first collects candidate ranges without holding the full range lock. For each target range, it triggers synchronous readahead, prepares folios, waits for writeback, locks the extent range, recollects targets under the lock, reserves delalloc space, sets `EXTENT_DELALLOC | EXTENT_DEFRAG`, marks folios dirty, and releases locks. The actual rewrite happens later through normal delalloc/writeback.

## Dependencies

Direct includes are scheduler support plus Btrfs `ctree.h`, `disk-io.h`, `transaction.h`, `locking.h`, `accessors.h`, `messages.h`, `delalloc-space.h`, `subpage.h`, `defrag.h`, `file-item.h`, `super.h`, and `compression.h`.

The implementation depends on C-tree search/COW APIs, filesystem root lookup, inode lookup, transactions, extent maps, extent IO bits, ordered extents, file extent item conversion, delalloc reservation, folio subpage helpers, compression constants and level validation, superblock write guards, and page-cache readahead/writeback.

## Integration Points

- Auto-defrag work is queued from inode write/fragmentation decisions elsewhere through `btrfs_add_inode_defrag()`.
- Worker or transaction contexts call `btrfs_run_defrag_inodes()` to drain queued work and wake unmount waiters afterward.
- Metadata defrag uses `ctree.c` traversal and COW routines, especially `btrfs_search_forward()`, `btrfs_find_next_key()`, and `btrfs_force_cow_block()`.
- File defrag integrates with ioctl range arguments and updates `range->start` so batched auto-defrag can resume later.
- Compression integration occurs when defrag flags request compression or no-compression; inode `defrag_compress` fields guide later writeback behavior.
- Incompat feature bits for LZO and ZSTD are set after successful compressed defrag writes are scheduled.

## Risks

- Auto-defrag queue records are keyed only by root and inode; duplicate handling must preserve the oldest useful transid and smallest useful threshold.
- Metadata defrag only runs on shareable roots and relies on repeated `-EAGAIN` progress; cancellation and closing paths must not leave stale progress.
- `btrfs_realloc_node()` force-COWs children for locality and validates transaction identity; stale transaction use aborts with `-EUCLEAN`.
- File defrag intentionally skips holes, prealloc extents, old generations, writeback extents, delalloc ranges, sufficiently large extents, and extents that cannot reduce fragment count; these filters can make requested defrag appear to do little work.
- Page preparation can return `-ETXTBSY` for large folios unless experimental support is enabled, and swapfiles are rejected.
- The code dirties folios and marks delalloc while holding extent locks; reservation and delalloc bit ordering is carefully arranged to avoid deadlocks with writeback and ordered extent completion.
- Compression option handling uses two ioctl flag formats; invalid type or level returns `-EINVAL`.

## Test/Build Signals

- `btrfs_auto_defrag_init()` returns `-ENOMEM` if the inode-defrag slab cache cannot be created; exit destroys the cache.
- Runtime assertions cover path locks, cluster/page alignment, folio preparation, target merge ordering, and transaction identity.
- Error/cancel signals include `-EAGAIN` for cancellation or partial metadata progress, `-EINVAL` for invalid ranges/compression options, `-ETXTBSY` for swapfiles or unsupported large folios, and negative errors from metadata search/COW and delalloc reservation.
- Useful tests should cover duplicate auto-defrag queue insertion, cleanup on unmount, batched resume through `range->start`, metadata progress across multiple transactions, forced compression and no-compression defrag, skipping delalloc/writeback/prealloc/hole ranges, and max-to-defrag limits.
