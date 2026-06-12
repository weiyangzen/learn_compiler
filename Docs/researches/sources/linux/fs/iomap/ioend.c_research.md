# Research: sources/linux/fs/iomap/ioend.c

## Purpose
This file manages iomap ioend lifecycle for buffered writeback, buffered reads, and direct-I/O completions that use `struct iomap_ioend`. It batches folio completion work, handles writeback errors, merges adjacent completions, and supports splitting oversized or zone-append ioends.

## Important APIs and Data Structures
Public symbols include `iomap_ioend_bioset`, `iomap_init_ioend`, `iomap_ioend_writeback_submit`, `iomap_add_to_ioend`, `iomap_finish_ioends`, `iomap_ioend_try_merge`, `iomap_sort_ioends`, and `iomap_split_ioend`. Core data is stored in `struct iomap_ioend`: embedded bio, inode, logical offset/size, sector, flags, parent pointer for splits, error state, and completion list links.

## Control Flow
Writeback builds bios through `iomap_add_to_ioend`, which derives ioend flags from iomap type and folio state, appends compatible folios to the cached ioend, or submits the old one and allocates a new ioend. `iomap_ioend_writeback_submit` finalizes integrity metadata and submits the bio, or simulates completion on error. Completion routes through `ioend_writeback_end_bio`; successful writeback finishes folios immediately, while errors are deferred to `failed_ioend_work` to avoid nested lock problems. `iomap_finish_ioends` completes merged chains and yields after large batches. `iomap_split_ioend` splits an ioend for hardware limits while preserving parent accounting.

## Dependencies
The file depends on bio integrity helpers, writeback control helpers, list sorting, fserror reporting, block queue limits, iomap sector calculations, `internal.h`, and iomap tracepoints.

## Integration Points
Buffered writeback code supplies `struct iomap_writepage_ctx` and filesystem `writeback_submit` callbacks. Direct I/O uses `iomap_finish_ioend_direct`, declared in `internal.h`. Filesystems with unwritten/shared extent completion rely on ioend flags to decide post-I/O metadata work.

## Risks
Risks cluster around completion context and lifetime: failed ioends are handed to workqueues, split ioends hold parent references, and merged ioends may be very large. Incorrect EOF clamping in append writeback could expose stale zero padding after crash recovery.

## Test and Build Signals
Tracepoint `iomap_add_to_ioend`, writeback error injection, integrity I/O, large sequential writeback, unwritten extent conversion, shared extent unsharing, and zone-append splitting provide the strongest signals.
