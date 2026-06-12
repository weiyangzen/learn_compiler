# Research: sources/linux/fs/zonefs/file.c

## Purpose
This file implements zonefs regular-file operations and address-space operations. It maps each zone-backed file through iomap, enforces sequential-zone write rules, handles direct and buffered I/O, implements reset/finish truncation, manages explicit open/close accounting, and reacts to I/O errors.

## Important APIs and Data Structures
- `zonefs_file_aops` provides read folio, readahead, writepages, dirty/release/invalidate/migrate, partial uptodate, error removal, and swap activation handlers.
- `zonefs_file_operations` provides open, release, fsync, mmap, llseek, read/write iterators, splice, and iopoll.
- `zonefs_read_iomap_begin` and `zonefs_write_iomap_begin` map file offsets to device sectors.
- `zonefs_file_truncate` resets sequential zones to size 0 or finishes them to capacity.
- `zonefs_file_dio_write`, `zonefs_file_buffered_write`, `zonefs_file_read_iter`, and `zonefs_file_splice_read` implement user I/O paths.
- `struct zonefs_inode_info::i_truncate_mutex` serializes mapping, truncation, and sequential write-pointer state.

## Control Flow
Reads lock the inode shared, clamp the request to the current inode size, and use either iomap direct I/O or generic buffered reads. Writes reject immutable/read-only cases and capacity overflow. Direct writes lock the inode, run common checks, require block alignment, and for sequential zones require `ki_pos == z_wpoffset`, advance `z_wpoffset` optimistically, and submit iomap direct I/O. Failed or partial sequential writes trigger error recovery to resynchronize with the device write pointer.

Buffered writes are allowed only for conventional zone files. Writeback maps conventional files through iomap and rejects sequential zones. Truncation is allowed only for sequential files and only to 0 or capacity, translating to zone reset or finish operations while serializing against DIO and mmap faults. Open/release optionally issue zone open/close operations for sequential writers when `explicit-open` is set.

## Dependencies
The file depends on Linux iomap, filemap, direct I/O, writeback, swap activation, mmap fault, inode locking, block flush, and splice helpers. It uses zonefs state and zone management helpers from `zonefs.h` and `super.c`.

## Integration Points
Inodes created by `super.c` install `zonefs_file_operations` and `zonefs_file_aops`. Error paths call `zonefs_io_error` from the super implementation. Sysfs counters for write-open and active sequential files are updated via super helpers when open/close/write/truncate changes zone state.

## Risks
Sequential-zone correctness depends on preserving append order and block alignment; async direct I/O with `IOCB_NOWAIT` is rejected because it can reorder writes. `z_wpoffset` is advanced before I/O completion and must be repaired on error. Explicit-open close failures can force read-only remount to avoid exhausting device zone resources. Mmap writable mappings must remain unavailable for sequential zones.

## Test and Build Signals
Build signals include iomap and zonefs helper declarations. Runtime tests should cover direct append writes, append flag handling, unaligned write rejection, buffered writes only on conventional files, reset/finish truncation, mmap restrictions, explicit-open resource limits, fsync flush behavior, and I/O error recovery.
