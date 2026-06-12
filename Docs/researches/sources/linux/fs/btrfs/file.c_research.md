# Research: sources/linux/fs/btrfs/file.c

## Purpose

`file.c` is the main Btrfs regular-file operation implementation. It connects VFS file operations to Btrfs delayed allocation, copy-on-write and nocow writes, file extent item mutation, fsync logging, mmap page faults, hole punching, preallocation, zero range, SEEK_DATA/SEEK_HOLE, and page-cache read/write paths.

## Important APIs/data structures

- VFS-facing objects: `struct file`, `struct inode`, `struct kiocb`, `struct iov_iter`, `struct vm_fault`, `struct vm_area_desc`, and `struct file_operations`.
- Btrfs metadata objects: `struct btrfs_inode`, `struct btrfs_root`, `struct btrfs_fs_info`, `struct btrfs_trans_handle`, `struct btrfs_path`, `struct btrfs_file_extent_item`, `struct btrfs_key`, and `struct btrfs_ref`.
- Extent/page-cache objects: `struct extent_state`, `struct extent_changeset`, `struct extent_map`, `struct btrfs_ordered_extent`, and `struct folio`.
- Public functions implemented here include `btrfs_dirty_folio()`, `btrfs_drop_extents()`, `btrfs_mark_extent_written()`, `btrfs_check_nocow_lock()`, `btrfs_check_nocow_unlock()`, `btrfs_write_check()`, `btrfs_buffered_write()`, `btrfs_do_write_iter()`, `btrfs_release_file()`, `btrfs_sync_file()`, `btrfs_replace_file_extents()`, `btrfs_find_delalloc_in_range()`, and `btrfs_fdatawrite_range()`.
- The exported `btrfs_file_operations` table wires `.llseek`, `.read_iter`, `.splice_read`, `.write_iter`, `.splice_write`, `.mmap_prepare`, `.open`, `.release`, `.fsync`, `.fallocate`, ioctl hooks, remap, uring command, and lease handling.

## Control flow

Buffered writes enter through `btrfs_file_write_iter()` and `btrfs_do_write_iter()`. `btrfs_do_write_iter()` rejects shutdown/error states, dispatches encoded writes to `btrfs_encoded_write()`, direct writes to `btrfs_direct_write()`, and regular buffered writes to `btrfs_buffered_write()`, then performs write synchronization when needed. `btrfs_buffered_write()` locks the inode, runs generic write checks and `btrfs_write_check()`, then repeatedly calls `copy_one_range()`. That helper faults user pages, reserves data/metadata or nocow metadata-only space, prepares a locked folio, waits for overlapping ordered extents, copies bytes, marks delalloc with `btrfs_dirty_folio()`, and releases unused reservations.

`btrfs_write_check()` updates file privileges and timestamps and expands holes before writes beyond EOF with `btrfs_cont_expand()`. `btrfs_check_nocow_lock()` handles nodatacow/prealloc writes by taking the root snapshot lock, locking and flushing ordered ranges, calling `can_nocow_extent()` over the requested range, and returning the writable prefix length. Positive callers must later call `btrfs_check_nocow_unlock()`.

Extent deletion and replacement are centered on `btrfs_drop_extents()` and `btrfs_replace_file_extents()`. `btrfs_drop_extents()` walks file extent items for an inode, splits extents when a removal range cuts through the middle, truncates leading or trailing overlap, batches full item deletion, updates delayed refs and `bytes_found`, and can reserve a slot for replacement insertion. `btrfs_replace_file_extents()` wraps that primitive in transactions and metadata reservations, fills explicit holes when `NO_HOLES` is not enabled, clears inode file-extent tracking beyond EOF, optionally inserts replacement extents with `btrfs_insert_replace_extent()`, updates inode timestamps/version, and returns a transaction to the caller on success.

Preallocation conversion uses `btrfs_mark_extent_written()`. It verifies that the target range lies within a prealloc extent, duplicates items for splits, adds/drops delayed refs to account for shared physical extents, merges with adjacent compatible regular extents via `extent_mergeable()`, and changes the selected range to `BTRFS_FILE_EXTENT_REG`.

Fsync enters through `btrfs_sync_file()`. It forces the range to the whole file, starts writeback with `start_ordered_ops()`, locks the inode and mmap state, starts writeback again to close races, decides fast versus full sync, waits for ordered extents or attaches them to the log context, skips logging if the inode is already durable, logs the dentry through the tree log, then either syncs the log or commits the transaction. Error and fallback paths release ordered extents, scratch buffers, inode locks, and propagate writeback errors.

Mmap writes use `btrfs_page_mkwrite()` through `btrfs_file_vm_ops`. The fault path reserves space before locking the folio, handles nocow fallback, updates file time, locks mmap and extent ranges, waits for ordered extents, trims reservation at EOF, marks delalloc, zeroes bytes beyond EOF, sets folio dirty/uptodate state, and returns `VM_FAULT_LOCKED` on success.

Hole punching and fallocate flow through `btrfs_fallocate()`. Punch hole calls `btrfs_punch_hole()`, which waits ordered ranges, zeroes unaligned boundary blocks with `btrfs_truncate_block()`, locks the aligned clean range with `btrfs_punch_hole_lock_range()`, then calls `btrfs_replace_file_extents()` without replacement info. Zero range calls `btrfs_zero_range()`, which avoids work for existing prealloc extents, zeroes written unaligned boundaries, reserves data/qgroup space, punches the aligned range, and preallocates replacement extents. Plain fallocate collects hole ranges into `struct falloc_range`, reserves qgroup/data space, calls `btrfs_prealloc_file_range()` for each range, and updates i_size if needed.

SEEK_DATA/SEEK_HOLE uses `btrfs_file_llseek()` and `find_desired_extent()`. It locks the inode shared, searches file extent items with readahead, treats explicit holes and prealloc extents as holes, accounts for implicit holes when `NO_HOLES` is enabled, and overlays dirty/ordered delalloc discovered by `btrfs_find_delalloc_in_range()` so unwritten page-cache data is reported as data.

Read/open/release/writeback helpers are thinner. `btrfs_file_open()` rejects shutdown, enables nowait and direct I/O modes, checks fsverity, and delegates generic open. `btrfs_file_read_iter()` tries direct read first and falls back to `filemap_read()` when needed. `btrfs_release_file()` frees per-file llseek/filldir private state and flushes on close when truncate requested it. `btrfs_fdatawrite_range()` calls `filemap_fdatawrite_range()` twice when async compressed extents were created.

## Dependencies

This file includes core kernel filesystem, page-cache, fallocate, file-locking, writeback, compat, Btrfs ioctl, UIO, iversion, and fsverity headers. Btrfs-local dependencies include `ctree.h`, `direct-io.h`, `disk-io.h`, `transaction.h`, `btrfs_inode.h`, `tree-log.h`, `locking.h`, `qgroup.h`, `compression.h`, `delalloc-space.h`, `reflink.h`, `subpage.h`, `fs.h`, `accessors.h`, `extent-tree.h`, `file-item.h`, `ioctl.h`, `file.h`, `super.h`, and `print-tree.h`.

## Integration points

The file is the VFS integration layer for regular Btrfs files. It calls into direct I/O, encoded I/O, compression/writeback, qgroup reservation, extent allocation/freeing, tree logging, transaction management, inode update, reflink/remap, ioctl, fsverity, and subpage folio helpers. It also consumes `file-item.c` services for hole extent insertion, file extent lookup, extent tracking, and disk-i-size safety. Other Btrfs code can call its exported helpers to drop or replace extents, dirty folios, run fsync, locate delalloc, or start writeback.

## Risks

The dominant risks are lock ordering, reservation symmetry, and metadata consistency. Buffered writes must avoid deadlocks between folio locks, extent locks, ordered extents, dirty throttling, and delalloc reservations. NOCOW paths must pair snapshot-lock acquisition and release exactly. Extent dropping/replacement can corrupt file extent items or delayed refs if split/merge boundaries, inline extents, `NO_HOLES`, or `bytes_found` accounting are mishandled. Fsync correctness depends on whole-file logging, ordered extent handling, checksum availability, and correct fallback to transaction commit. SEEK_DATA/SEEK_HOLE must combine btree extents with delalloc/ordered state or userspace sees stale holes/data. Mmap page faults reserve before folio lock to avoid deadlock and must recheck EOF/truncate races after locking.

## Test/build signals

Build signals include successful compilation of `btrfs_file_operations` and all referenced local helpers under the selected kernel configuration. Runtime validation should cover buffered writes, direct writes, encoded writes, nowait writes, writes past EOF, nodatacow/prealloc writes, mmap dirty faults, fsync fast and full paths, log replay, hole punching, zero range, keep-size and extending fallocate, prealloc-to-written conversion, reflink/dedupe replacement, SEEK_DATA/SEEK_HOLE with delalloc, shutdown/error rejection, fsverity open, and compressed writeback. Useful failure signals include lockdep reports, reservation leaks, transaction aborts, checksum holes after fsync replay, incorrect inode byte counts, and tree-checker errors for malformed file extent items.
