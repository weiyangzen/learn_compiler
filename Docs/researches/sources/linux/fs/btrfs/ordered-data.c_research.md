# Research: sources/linux/fs/btrfs/ordered-data.c

## Purpose
This file manages Btrfs ordered extents: pending file-data writes whose I/O must finish before metadata such as file extent items and checksums are finalized. It allocates and indexes ordered extents, tracks outstanding bytes, queues completion work, coordinates waits by inode/root/filesystem, handles qgroup and delalloc accounting, supports logging lookups, and can split ordered extents.

## Important APIs/Data Structures
- Public allocation/lifetime APIs are `btrfs_alloc_ordered_extent`, `btrfs_put_ordered_extent`, `btrfs_remove_ordered_extent`, `ordered_data_init`, and `ordered_data_exit`.
- Completion APIs are `btrfs_finish_ordered_extent`, `btrfs_mark_ordered_io_finished`, `btrfs_dec_test_ordered_pending`, and `btrfs_mark_ordered_extent_error`.
- Wait/lookup APIs are `btrfs_start_ordered_extent_nowriteback`, `btrfs_wait_ordered_range`, `btrfs_wait_ordered_extents`, `btrfs_wait_ordered_roots`, `btrfs_lookup_ordered_extent`, `btrfs_lookup_ordered_range`, `btrfs_lookup_first_ordered_extent`, and `btrfs_lookup_first_ordered_range`.
- Logging and range-lock helpers are `btrfs_get_ordered_extents_for_logging`, `btrfs_lock_and_flush_ordered_range`, and `btrfs_try_lock_ordered_range`.
- `btrfs_ordered_extent_cache` is the slab cache for `struct btrfs_ordered_extent`.

## Control Flow
Allocation validates exactly one ordered extent type flag, handles qgroup reservation transfer or release depending on COW/NOCOW, allocates from the slab cache, initializes refs/lists/wait/completion state, grabs an inode reference, and increments outstanding extent accounting. Insertion adds a tree reference, inserts into the per-inode red-black tree without overlap, updates global ordered byte accounting, and links the extent into the root and filesystem ordered lists.

I/O completion decrements `bytes_left` under `ordered_tree_lock`. When the last byte completes, the code sets `BTRFS_ORDERED_IO_DONE`, wakes waiters, takes a work reference, and queues `finish_ordered_fn()` on either the freespace or normal endio worker. Errors set `BTRFS_ORDERED_IOERR` and record mapping writeback error state.

Removal clears accounting, removes the extent from the inode rb-tree and root list, sets `BTRFS_ORDERED_COMPLETE`, wakes waiters, handles transaction pending-ordered counts, releases delalloc metadata, and leaves references to be dropped separately.

Wait helpers start writeback for dirty non-direct ranges, wait for `BTRFS_ORDERED_COMPLETE`, or schedule root-wide flush work through `flush_workers`. Range helpers repeatedly lock the io tree, look for overlapping ordered extents, unlock and flush them, then retry until the range is locked without pending ordered extents.

Splitting creates a new ordered extent for the first portion of an existing uncompressed extent, adjusts file/disk offsets and lengths under both root and inode locks, moves checksum sums covering the split prefix, and inserts the new extent into both ordered indexes.

## Dependencies
The file depends on kernel slab caches, rbtrees, lists, completions, wait queues, writeback/filemap helpers, atomic/refcount APIs, and block group types. Btrfs dependencies include inode/root/fs_info structures, transactions, qgroups, delalloc metadata, extent I/O locks, compression flags, subpage/file helpers, block groups, async workqueues, lockdep maps, and tracepoints.

## Integration Points
- Writeback and direct I/O create ordered extents before submitting data I/O, then call completion APIs as bios finish.
- Metadata finalization code, outside this file, is reached through queued `btrfs_finish_ordered_io()` work.
- Fsync/logging uses ordered extent lookups and `log_list` references to account for extents not yet completed.
- Transaction commit waits on pending ordered extents through root/fs ordered lists and transaction pending counts.
- Qgroup and delalloc-space code rely on ordered extent creation/removal to move and release reservations correctly.
- Snapshot creation and range operations call wait/flush helpers to make data state stable.

## Risks
- Overlapping ordered extents are fatal and trigger `btrfs_panic`; tree insertion and splitting must preserve non-overlap.
- Reference ownership is subtle: tree, caller, workqueue, logging, and wait paths all take/drop refs independently.
- Completion can be reported by range or by cached ordered extent; byte accounting must not underflow or finish twice.
- Error handling for COW writes sets inode state so fast fsync waits for ordered completion before logging unwritten extent maps.
- Root ordered lists are protected by different locks than inode rb-trees; split and wait paths must hold the right locks to avoid races.
- Compressed and encoded extents have different disk and logical sizes; release and split logic must respect those constraints.

## Test/Build Signals
- `ordered_data_init()` must create the slab cache successfully at module/filesystem init and `ordered_data_exit()` must destroy it cleanly.
- Tests should cover buffered, direct, compressed, NOCOW, PREALLOC, and encoded writes through ordered extent lifecycle.
- Concurrency tests should exercise overlapping write rejection, range wait/flush, root-wide ordered waits, transaction pending waits, fsync logging lookups, and snapshot waits.
- Fault injection should cover write I/O errors, qgroup reservation failures, slab allocation failures, and transaction aborts marking ordered extents with IOERR.
- Split tests should verify checksum movement, length/offset accounting, completed versus incomplete extents, and rejection of compressed or partially inconsistent extents.
