# Research: sources/linux/fs/xfs/xfs_file.c

## Purpose
This file is the VFS file operations implementation for regular files and directories on XFS. It handles read, write, direct I/O, DAX, atomic writes, zoned writes, fsync, splice, fallocate, reflink remap, mmap faults, open/release, directory reads, and seek operations.

## Important APIs and Data Structures
- `xfs_file_operations` and `xfs_dir_file_operations` are the VFS operation tables.
- `xfs_is_falloc_aligned` checks alignment to the inode allocation unit.
- Read paths include buffered, direct, DAX, and splice helpers.
- Write paths include common write checks, EOF zeroing, direct aligned/unaligned/zoned/atomic helpers, DAX writes, buffered writes, and zoned buffered writes.
- Fallocate paths cover punch, collapse, insert, zero, unshare, and allocate range modes.
- `xfs_file_vm_ops` provides mmap fault, huge fault, page_mkwrite, and pfn_mkwrite handlers.

## Control Flow
Reads reject shutdown, update stats, and dispatch to DAX, direct I/O, or buffered reads under IOLOCK as needed. Writes reject zero-length and shutdown, validate atomic-write constraints, choose DAX first, try direct I/O when requested, and fall back to buffered only for reflink CoW bounce cases. Common write checks apply generic limits, break layouts, upgrade locks for security privilege removal, zero gaps beyond EOF, and call `kiocb_modified`.

Direct writes enforce sector alignment and route to unaligned serialization, zoned reservation, atomic write selection, or regular aligned iomap DIO. Completion updates stats, converts CoW or unwritten extents, and extends file size safely. Fallocate takes IOLOCK and MMAPLOCK exclusively, drains DIO, modifies file data or size depending on mode, and forces the log for synchronous writers. Remap validates reflink support, prepares source/destination, remaps blocks, updates destination metadata, and returns partial results according to remap flags. Mmap faults serialize against truncate/remap and use DAX or iomap page_mkwrite paths.

## Dependencies
The file depends on VFS file APIs, iomap, DAX, block device cache flush, XFS inode locks, transactions, bmap utilities, directory code, ioctl dispatch, tracepoints, log forcing, icache/blockgc, pNFS, reflink, aops/iomap ops, zoned allocation, errortags, file locks, and memory-fault infrastructure.

## Integration Points
The exported operation tables connect XFS to the Linux VFS. The write paths integrate with `xfs_iomap`, reflink, zone allocator, inode size update code, and transaction logging. Directory operations call `xfs_readdir` and directory readahead. Ioctl callbacks are provided by `xfs_ioctl.c`.

## Risks
The highest-risk areas are lock upgrades/demotions around IOLOCK/MMAPLOCK, direct I/O EOF extension races, unaligned DIO serialization, reflink CoW fallback, zoned reservation accounting, DAX synchronous fault behavior, atomic-write fallback from hardware to CoW, and fallocate size updates around crash consistency.

## Test and Build Signals
Tests should cover buffered/direct/DAX read-write, NOWAIT locking, unaligned direct I/O, reflink CoW direct fallback, atomic writes, zoned writes and mmap faults, all fallocate modes, remap partial returns, fsync with external log/rt devices, EOF block release on close, SEEK_DATA/SEEK_HOLE, and mmap write faults. The visible source has duplicated lines in `xfs_ilock_iocb_for_write`, `xfs_falloc_insert_range`, and `xfs_dir_open`; `xfs_dir_open` in particular shows a duplicated `if` and would be a compile/build signal.
