# Research: sources/linux/fs/btrfs/ordered-data.h

## Purpose
This header defines the ordered extent data model and public ordered-data API. Ordered extents represent in-flight file writes that have data I/O pending or completed but still need metadata/checksum finalization before the filesystem can treat the range as fully committed.

## Important APIs/Data Structures
- `struct btrfs_ordered_sum` records checksum ranges with a flexible `sums[]` array.
- The ordered extent flag enum includes status bits (`IO_DONE`, `COMPLETE`, `IOERR`, `TRUNCATED`, logging/pending bits), mutually exclusive type bits (`REGULAR`, `NOCOW`, `PREALLOC`, `COMPRESSED`), and modifiers (`ENCODED`, `DIRECT`).
- `BTRFS_ORDERED_EXCLUSIVE_FLAGS` and `BTRFS_ORDERED_TYPE_FLAGS` define valid type masks.
- `struct btrfs_ordered_extent` stores file extent geometry, disk geometry, bytes left, truncation length, flags, compression type, qgroup reservation, refcount, inode pointer, checksum/log/root/work/bioc lists, wait queue, rb node, work items, and completion.
- `struct btrfs_file_extent` is a compact description of the target file extent item for write operations.
- Public prototypes cover allocation, checksum insertion, lookup, completion, waits, range locking/flushing, splitting, error marking, and slab init/exit.

## Control Flow
Writers allocate an ordered extent from a `btrfs_file_extent` description and type flags, attach checksums through `btrfs_add_ordered_sum()`, and submit I/O. End I/O paths mark bytes complete through `btrfs_finish_ordered_extent()`, `btrfs_mark_ordered_io_finished()`, or `btrfs_dec_test_ordered_pending()`. Waiters use lookup/start/wait helpers to force writeback and wait for `BTRFS_ORDERED_COMPLETE`.

`btrfs_start_ordered_extent()` is an inline convenience wrapper over `btrfs_start_ordered_extent_nowriteback()` with no writeback-exclusion window. Range lock helpers combine extent I/O tree locking with ordered extent lookup to ensure no pending ordered extent overlaps a range.

## Dependencies
The header depends on kernel list, refcount, completion, rbtree, waitqueue, and Btrfs async-thread definitions. It forward declares inode, page, extent state, block group, Btrfs inode/root/fs_info structures to keep the interface independent from full definitions.

## Integration Points
- Writeback, direct I/O, compressed I/O, encoded I/O, fsync logging, transaction commit, snapshot creation, and truncation paths all use the ordered-data API.
- Checksum code passes `btrfs_ordered_sum` instances to ordered extents for later insertion.
- Qgroup/delalloc accounting relies on the geometry and flags stored in `btrfs_ordered_extent`.
- `bio.c` and completion code can hold ordered refs and attach bioc state through `bioc_list`.

## Risks
- Exactly one exclusive type flag must be set, and `DIRECT`/`ENCODED` combinations are constrained; invalid flags corrupt completion and accounting assumptions.
- `disk_num_bytes`, `num_bytes`, `ram_bytes`, and `offset` differ for compressed/encoded writes, so callers must populate `btrfs_file_extent` consistently.
- The struct contains multiple list memberships with different lock domains; callers must remove from the correct list before dropping refs.
- Waiters rely on `BTRFS_ORDERED_COMPLETE`, not merely `IO_DONE`, because metadata insertion must also finish.

## Test/Build Signals
- Build success verifies all users agree on the flag enum and structure layout.
- Tests should cover each ordered extent type and modifier combination, checksum list handling, refcount lifetime, range lookups, ordered waits, and splitting.
- Debug/assert builds should catch invalid flag combinations and impossible byte accounting.
