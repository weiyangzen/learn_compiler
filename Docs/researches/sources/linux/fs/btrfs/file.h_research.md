# Research: sources/linux/fs/btrfs/file.h

## Purpose

`file.h` declares the public Btrfs file-operation helpers implemented mainly in `file.c`. It exposes the VFS `file_operations` table and internal entry points for fsync, buffered writes, extent dropping/replacement, dirty folio setup, nocow write checks, delalloc discovery, and data writeback.

## Important APIs/data structures

- `extern const struct file_operations btrfs_file_operations` is the VFS operation table for regular Btrfs files.
- Extent mutation APIs:
  - `btrfs_drop_extents()` removes or splits file extent items over a range.
  - `btrfs_replace_file_extents()` drops a range and optionally inserts replacement extent metadata.
  - `btrfs_mark_extent_written()` converts preallocated extents to regular extents.
- Write APIs:
  - `btrfs_do_write_iter()` dispatches encoded, direct, or buffered writes.
  - `btrfs_buffered_write()` performs buffered page-cache writes.
  - `btrfs_write_check()` handles privilege/time updates and pre-write expansion.
  - `btrfs_dirty_folio()` marks a written folio uptodate, dirty, and delalloc.
- Synchronization and cleanup APIs:
  - `btrfs_sync_file()` implements fsync.
  - `btrfs_release_file()` frees per-file private state.
  - `btrfs_fdatawrite_range()` starts data writeback with Btrfs compression awareness.
- NOCOW/delalloc APIs:
  - `btrfs_check_nocow_lock()` and `btrfs_check_nocow_unlock()` protect ranges that can be written without COW.
  - `btrfs_find_delalloc_in_range()` finds dirty or ordered delalloc ranges for SEEK_HOLE/SEEK_DATA and related users.

## Control flow

This header contains declarations only. The exposed flow is that VFS calls enter through `btrfs_file_operations`, then dispatch into read/write/mmap/fsync/fallocate helpers. Internal callers use the extent mutation helpers under inode/range locks and transactions, and use dirty-folio and writeback helpers when moving page-cache writes into delayed allocation and ordered extents.

## Dependencies

The header includes `linux/types.h` and forward-declares kernel and Btrfs types including `struct file`, `struct kiocb`, `struct iov_iter`, `struct inode`, `struct folio`, `struct extent_state`, `struct btrfs_inode`, `struct btrfs_root`, `struct btrfs_path`, `struct btrfs_drop_extents_args`, `struct btrfs_replace_extent_info`, and `struct btrfs_trans_handle`.

## Integration points

The VFS uses `btrfs_file_operations` for regular file methods. Btrfs inode, direct I/O, encoded I/O, reflink/dedupe, truncate, fallocate, and tree-log paths integrate through these declarations to coordinate extent item mutation, page-cache dirtying, and fsync. `file-item.h` complements this header by exposing lower-level checksum and file extent item helpers used by the implementation.

## Risks

Several declarations imply strict locking and transaction preconditions that are not visible in the prototype. `btrfs_replace_file_extents()` requires a locked range and inode and may return a live transaction through `trans_out`. `btrfs_check_nocow_lock()` must be paired with `btrfs_check_nocow_unlock()` only on positive success. `btrfs_dirty_folio()` expects the caller to have prepared reservation and extent-state context correctly. Misuse can leak reservations, corrupt extent accounting, or deadlock around inode, mmap, ordered-extent, and btree locks.

## Test/build signals

Build signals are that all users agree on these prototypes and `btrfs_file_operations` links successfully. Runtime signals include successful generic VFS operations on Btrfs regular files: buffered and direct writes, fsync, mmap writes, hole punching, fallocate, SEEK_DATA/SEEK_HOLE, close-time flushes, and remap/reflink operations without lockdep, reservation, or tree consistency failures.
