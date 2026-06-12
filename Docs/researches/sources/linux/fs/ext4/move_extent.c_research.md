# Research: sources/linux/fs/ext4/move_extent.c

## Purpose

`move_extent.c` implements ext4 online extent movement, the kernel side of defragmentation-style block exchange between an original file and a donor file. Its public entry point, `ext4_move_extents()`, validates two regular files, walks the requested logical block range, and swaps mapped extents while preserving user data when necessary.

The file is intentionally conservative: it rejects unsupported feature combinations such as bigalloc, DAX, encrypted files, data journaling, quota files, non-extent files, and swap files. That keeps the extent swap logic focused on ordinary extent-backed regular files where page-cache and extent-tree state can be coordinated.

## Important APIs and Data Structures

- `struct mext_data` carries the original inode, donor inode, current original `ext4_map_blocks` result, and current donor logical block.
- `ext4_move_extents()` is the exported operation that validates inputs, waits for direct I/O, maps original extents, invokes the per-extent mover, and reports `moved_len`.
- `mext_move_extent()` performs one journaled extent swap and optional data copy for a mapped range.
- `mext_move_begin()` locks matching folios from both files, revalidates the original extent status sequence, maps the donor range, and classifies the operation as skip, extent-only move, or copy-data move.
- `mext_folio_double_lock()` and `mext_folio_double_unlock()` enforce stable folio locking order by inode pointer to avoid deadlocks.
- `ext4_double_down_write_data_sem()` and `ext4_double_up_write_data_sem()` lock both inode extent trees while calling `ext4_swap_extents()`.

## Control Flow

`ext4_move_extents()` starts by locking both non-directory inodes against truncate. It runs `mext_check_validity()` for filesystem and inode feature checks, waits for direct I/O on both files, then adjusts the logical range with `mext_check_adjust_range()` so it fits both file sizes and preserves page-relative alignment.

The main loop maps the original file with `ext4_map_blocks()`. Holes and delayed allocations are skipped by advancing the logical range. Mapped or unwritten ranges are passed to `mext_move_extent()`. Failures can be retried for stale extent-status sequence numbers, ENOSPC allocation retries, and transient EBUSY conditions after forcing a journal commit.

`mext_move_extent()` starts a `EXT4_HT_MOVE_EXTENTS` transaction and marks fast commit ineligible for the filesystem. It locks both folios, validates that the original mapping has not changed, and decides whether data must be copied. If the original contains initialized data or the donor is not also unwritten, it reads the original folio data up to date before releasing folio buffers and swapping extents. After `ext4_swap_extents()` succeeds, it recreates original inode buffers over the swapped range and records the write in the journal. If that post-swap data write setup fails, it attempts to swap the extents back and reports possible data loss if repair fails.

## Dependencies

This file depends on ext4 core mapping and journaling APIs from `ext4.h`, `ext4_jbd2.h`, and `ext4_extents.h`. Important external calls include `ext4_map_blocks()`, `ext4_get_block()`, `ext4_swap_extents()`, `ext4_journal_start()`, `ext4_jbd2_inode_add_write()`, `ext4_discard_preallocations()`, and retry helpers such as `ext4_should_retry_alloc()`.

It also uses core kernel folio, buffer-head, filemap, quota, direct-I/O, and writeback primitives. Tracepoints `trace_ext4_move_extent_enter()` and `trace_ext4_move_extent_exit()` provide observability.

## Integration Points

The operation is typically reached from ext4 ioctl handling for moving extents. It integrates with:

- The extent status cache through `EXT4_I(inode)->i_es_seq`, used to detect mapping changes while folio locks were not held.
- The page cache and buffer-head layer, because data-preserving swaps require uptodate original folio data and rebuilt mapped buffers.
- JBD2 transactions, because extent-tree changes and associated data write ordering must be journaled.
- Fast commit policy, which is disabled for move extent operations using `EXT4_FC_REASON_MOVE_EXT`.
- Preallocation state, discarded after any successful movement so future allocation decisions do not retain stale assumptions.

## Risks

The highest risk is preserving data correctness while physical blocks are swapped. The code mitigates this by rechecking extent status under folio lock, refusing busy folios whose buffers cannot be released, pinning written data to the transaction, and attempting repair if post-swap buffer recreation fails.

Concurrency is another risk. The implementation orders inode semaphores and folio locks consistently, waits for direct I/O, and locks both non-directory inodes against truncate. Any future change that relaxes these ordering rules could introduce deadlocks or stale mapping swaps.

Feature coverage is intentionally narrow. Adding support for encrypted files, DAX, bigalloc, or data journaling would require reworking assumptions about block identity, data transformation, and journal ordering.

## Test and Build Signals

Useful build signals are successful ext4 compilation with `CONFIG_EXT4_FS`, tracepoint availability, and no lockdep warnings around nested `i_data_sem` acquisition. Runtime test signals include successful online defragmentation or move-extent ioctl tests over initialized, unwritten, sparse, and donor-hole ranges.

Targeted tests should exercise partial folio moves, page-relative alignment rejection, donor/original EOF adjustment, ENOSPC retry paths, EBUSY retry after journal commit, and crash recovery after a successful extent swap. Data comparison before and after move-extents is the most important functional signal.
