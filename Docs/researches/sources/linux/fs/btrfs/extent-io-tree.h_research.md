# Research: sources/linux/fs/btrfs/extent-io-tree.h

## Purpose
`extent-io-tree.h` defines the Btrfs range-state API and data structures used to track byte-range flags for inode I/O, metadata transactions, relocation, device allocation, log checksum ranges, and tests.

## Important APIs/Data Structures
- Extent state bits include `EXTENT_DIRTY`, `EXTENT_LOCKED`, `EXTENT_DIO_LOCKED`, `EXTENT_DELALLOC`, `EXTENT_BOUNDARY`, `EXTENT_NODATASUM`, reservation/accounting bits, ordered-completion bits, `EXTENT_CLEAR_ALL_BITS`, and control bit `EXTENT_NOWAIT`.
- Derived masks include `EXTENT_DO_ACCOUNTING`, `EXTENT_CTLBITS`, `EXTENT_LOCK_BITS`, and device-allocation aliases such as `CHUNK_ALLOCATED`, `CHUNK_TRIMMED`, and `CHUNK_STATE_MASK`.
- Owner IDs identify how a tree is used: fs pinned/excluded extents, btree inode I/O, inode I/O, relocation blocks, transaction dirty pages, root dirty log pages, inode file extents, log checksum range, selftest, and device allocation state.
- `struct extent_io_tree` stores an rb-root, owner context union, owner ID, and lock.
- `struct extent_state` stores inclusive range boundaries, rb-node, wait queue, refcount, state bits, and optional debug leak tracking.
- Declared APIs cover lifecycle, set/clear/convert, lock/unlock/try-lock, search/count/test, cached-state iteration, and slab cache setup/teardown.

## Control Flow
The header provides small inline wrappers around bit operations: `btrfs_lock_extent()`, `btrfs_try_lock_extent()`, `btrfs_unlock_extent()`, `btrfs_clear_extent_dirty()`, `btrfs_lock_dio_extent()`, `btrfs_try_lock_dio_extent()`, and `btrfs_unlock_dio_extent()`. These map common operations to generic set/clear functions with the correct lock or dirty bit masks.

## Dependencies
- Linux rbtrees, spinlocks, refcounts, lists, and wait queues.
- Btrfs `misc.h` for bit-enum helpers and forward declarations for `btrfs_fs_info`, `btrfs_inode`, and `extent_changeset`.

## Integration Points
- Used by the implementation in `extent-io-tree.c` and by Btrfs subsystems that need byte-range state tracking.
- Inode owner trees connect to inode delalloc accounting in the implementation.
- Device allocation trees reuse the extent-state bits through `CHUNK_*` aliases and must avoid bits with special range-operation semantics.

## Risks
- The bit namespace mixes real state bits and control bits; callers must not persist or test `EXTENT_NOWAIT` as ordinary range state.
- Some bits have strict clearing rules, especially `EXTENT_DELALLOC_NEW`, which should be cleared only at ordered extent completion or error paths described in the header.
- Inline wrappers hide inclusive `[start, end]` semantics; callers must pass valid inclusive ends.
- Device allocation aliases intentionally avoid special lock/boundary/accounting bits; using the wrong bit can trigger unintended split/wakeup/accounting behavior.

## Test/Build Signals
- Compile signals include all declared functions matching `extent-io-tree.c` and callers using the correct owner IDs and bit masks.
- Functional signals include successful range lock/unlock, delalloc dirty clearing with accounting, DIO lock behavior, chunk allocation state tracking, and extent-state cache initialization during module/filesystem setup.
