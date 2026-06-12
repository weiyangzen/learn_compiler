# Research: sources/linux/include/linux/iomap.h

## Purpose
This header defines the iomap interface, a filesystem/block mapping abstraction used for buffered I/O, direct I/O, writeback, fiemap, hole/data seeking, DAX, swapfile activation, and page-cache operations. It lets filesystems describe file offsets as typed extents while common code handles I/O mechanics.

## Important APIs/Data Structures
`struct iomap` describes an extent with disk `addr`, file `offset`, `length`, type, flags, block device, DAX device, inline data, private data, and validity cookie. Types include `IOMAP_HOLE`, `IOMAP_DELALLOC`, `IOMAP_MAPPED`, `IOMAP_UNWRITTEN`, and `IOMAP_INLINE`. `struct iomap_ops` provides `iomap_begin()` and `iomap_end()`. `struct iomap_iter` carries iteration state, destination map, source map, flags, folio batch, and private data. Other major structures include `iomap_write_ops`, `iomap_ioend`, `iomap_writeback_ops`, `iomap_writepage_ctx`, `iomap_read_ops`, `iomap_read_folio_ctx`, and `iomap_dio_ops`.

## Control Flow
Callers initialize an iterator and repeatedly call `iomap_iter()` to obtain mappings, process `iomap_length()` bytes, and advance with `iomap_iter_advance()` or `iomap_iter_advance_full()`. Buffered writes use `iomap_file_buffered_write()` with optional filesystem folio operations. Writeback builds `iomap_ioend` chains and completes them through finish/merge/sort helpers. Direct I/O flows through `iomap_dio_rw()` or `__iomap_dio_rw()` and completes with `iomap_dio_complete()`.

## Dependencies
The header depends on atomic operations, bitmaps, block types/devices, mm and folio types, and folio batches. Conditional features depend on buffer heads, block integrity, FS DAX, swap, and block support.

## Integration Points
Filesystems implement `iomap_ops` and optional read/write/direct I/O ops to reuse generic page-cache, writeback, direct I/O, fiemap, bmap, zeroing, truncate, unshare, and page fault helpers. Block code integrates through bios, `bio_set`, and sector calculations.

## Risks
Extent flags carry semantic obligations: new blocks may require zeroing, shared blocks may require unshare, unwritten extents require conversion, and stale mappings must be refreshed. Inline data length must be validated before access. Direct I/O flags alter fallback, waiting, alignment, and bounce behavior. Filesystems must call finish helpers after successful read/writeback submission.

## Test/Build Signals
Build coverage should include block, swap, DAX, buffer-head, and integrity variants. Runtime tests should cover buffered writes, short writes, reflink unshare, inline data, writeback completion, direct I/O alignment and partial faults, FIEMAP, seek hole/data, and swapfile activation where supported.
