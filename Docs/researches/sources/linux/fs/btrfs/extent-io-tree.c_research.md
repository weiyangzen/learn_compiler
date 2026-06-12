# Research: sources/linux/fs/btrfs/extent-io-tree.c

## Purpose
`extent-io-tree.c` implements Btrfs extent state tracking over byte ranges using an rb-tree. It stores and mutates flags such as dirty, locked, delalloc, boundary, and direct-I/O locked; supports splitting/merging states; waits on locked ranges; records changesets; and provides query helpers used by inode I/O, metadata transactions, device allocation, and tests.

## Important APIs/Data Structures
- `struct extent_io_tree`: rb-root plus owner context, fs_info/inode pointer, and spinlock.
- `struct extent_state`: inclusive `[start, end]` range, rb-node, wait queue, refcount, state bits, and optional debug leak list.
- Public lifecycle APIs: `btrfs_extent_io_tree_init()`, `btrfs_extent_io_tree_release()`, `btrfs_extent_state_init_cachep()`, and `btrfs_extent_state_free_cachep()`.
- Public mutation APIs: `btrfs_set_extent_bit()`, `btrfs_clear_extent_bit_changeset()`, `btrfs_clear_record_extent_bits()`, `btrfs_set_record_extent_bits()`, `btrfs_convert_extent_bit()`, `btrfs_lock_extent_bits()`, `btrfs_try_lock_extent_bits()`, and `btrfs_free_extent_state()`.
- Public query APIs: `btrfs_find_first_extent_bit()`, `btrfs_find_first_clear_extent_bit()`, `btrfs_find_contiguous_extent_bit()`, `btrfs_find_delalloc_range()`, `btrfs_count_range_bits()`, `btrfs_test_range_bit_exists()`, `btrfs_get_range_bits()`, `btrfs_test_range_bit()`, and `btrfs_next_extent_state()`.

## Control Flow
Initialization creates the rb-root and lock; slab cache initialization creates `btrfs_extent_state` objects. Allocation sets refs, wait queue, empty rb-node, and debug tracking. Release detaches the entire tree, asserts no lock bits/waiters remain, and frees all states.

State setting is driven by `set_extent_bit()`. It searches for the target offset, inserts new ranges for holes, splits existing states at range boundaries, rejects exclusive lock-bit conflicts with `-EEXIST`, sets requested bits, updates changesets/delalloc accounting, caches useful states, and merges adjacent compatible ranges.

Clearing is driven by `btrfs_clear_extent_bit_changeset()`. It optionally expands delete requests, normalizes delalloc accounting bits, finds overlapping states, splits boundary states when needed, clears bits, wakes waiters for lock bits, removes empty states, and merges survivors.

`btrfs_convert_extent_bit()` combines set and clear operations for mergeable bits such as delalloc-to-dirty transitions. Locking wrappers call `set_extent_bit()` with exclusive bits; blocking lock retries wait through `wait_extent_bit()`, while try-lock rolls back any partial lock range on conflict.

Query helpers search the rb-tree for matching bits, clear regions, contiguous runs, delalloc ranges, or complete range coverage. Cached-state parameters are used to avoid repeated rb-tree walks in sequential callers.

## Dependencies
- Linux rbtrees, spinlocks, slab cache, wait queues, refcounts, scheduler rescheduling, and tracepoints.
- Btrfs extent I/O types from `extent_io.h`, inode delalloc accounting from `btrfs_inode.h`, messages/panic helpers, and optional debug/leak instrumentation.
- `struct extent_changeset` and ulist support are used through helper calls visible in this file.

## Integration Points
- Inode I/O trees use owner `IO_TREE_INODE_IO` and trigger delalloc accounting hooks on set/clear/split/merge.
- Transaction dirty pages, pinned extents, excluded extents, device allocation state, log csum ranges, relocation blocks, and selftests use the same range-state machinery with different owner IDs.
- Locking wrappers are used by writeback, direct I/O, ordered extent completion, invalidation, and metadata cleanup paths.
- Tracepoints emit set/clear/convert and allocation/free activity for observability.

## Risks
- Inclusive range arithmetic around `end + 1`, `start - 1`, and `(u64)-1` can overflow if callers pass invalid ranges.
- Splitting/merging while dropping locks for allocation/reschedule is race-sensitive; cached states must be refcounted and revalidated with `extent_state_in_tree()`.
- Lock-bit wakeups depend on clearing state under the tree lock; missed wakeups can deadlock waiters.
- Delalloc accounting is coupled to state split/merge/set/clear paths only for `IO_TREE_INODE_IO`; owner misuse can corrupt counters.
- Changeset accounting panics on unexpected ulist failures, so callers must treat changesets as kernel-internal critical bookkeeping.

## Test/Build Signals
- Build signals include slab cache initialization, tracepoint declarations, and prototypes matching `extent-io-tree.h`.
- Unit-style signals should cover range insertions, hole filling, boundary splits, adjacent merges, lock conflicts, wait/wakeup behavior, cached-state reuse, changeset byte/range accounting, and clear-all deletion.
- Runtime signals include no leaked extent states under debug, no waiters left at tree release, correct delalloc/dirty counters, and stable behavior under writeback/direct-I/O contention.
