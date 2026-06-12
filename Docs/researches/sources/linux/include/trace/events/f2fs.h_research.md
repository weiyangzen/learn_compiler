# Research: sources/linux/include/trace/events/f2fs.h

## Purpose
This header defines the `f2fs` trace system for Flash-Friendly File System activity. It covers inode lifecycle, sync/fsync, unlink/truncate, mapping, garbage collection, lookup/rename/readdir, fallocate and direct I/O, bio submission, folio read/write, checkpointing, discard/zone reset/flush, extent trees, dirty inode sync, shutdown, compression, iostat, bmap/fiemap, data read/write latency, lock elapsed time, and priority updates.

## Important APIs/data structures
The header registers many enum values with `TRACE_DEFINE_ENUM`, including F2FS block/data/temp types, current segment types, GC modes, allocation modes, request flags, checkpoint reasons and phases, shutdown modes, compression algorithms, and extent types. Helper printers decode bio ops/flags, file types, GC policies, checkpoint reasons, compression algorithms, inode types, and lock names. Event classes group common payloads for inodes, inode exits, truncate operations, truncate nodes, folio bio submission, bios, folios, mmap faults, discard/reset-zone operations, extent-tree sync, compression start/end, read/write start/end, and priority updates.

## Control flow
The tracepoints snapshot VFS and F2FS-private state at major operation boundaries. Many events are enter/exit pairs that include device, inode, nid, file offset, block address, length, return code, or elapsed time. GC events record victim and segment selection details; bio events record operation flags, page/block locations, and temperatures; checkpoint events record reason and phase; extent events record cache lookup/update ranges; compression events record cluster/index/count details.

## Dependencies
The file depends on F2FS internal definitions supplied by its includers, plus VFS inode, folio, bio, block, writeback, and tracing helpers. It uses block-layer helpers such as `blk_op_str()`, request flag constants, device major/minor formatting, and F2FS macros for inode and superblock private state.

## Integration points
F2FS core, node/data segment management, GC, checkpoint, compression, extent cache, discard, and I/O paths call these tracepoints. They are designed for performance analysis and correctness debugging of log-structured allocation, cleaning, checkpoint latency, write amplification, and compression behavior.

## Risks
This is a broad and tightly coupled observability header. Internal F2FS struct or enum changes can silently make trace output misleading if the helper printers are not updated. Several events run in hot writeback, bio, and GC paths; enabling them can produce high volume. Pointer and inode/block identifiers may be sensitive in production traces.

## Test/build signals
Compilation of F2FS with tracing catches most missing constants and struct-field mismatches. Runtime validation should enable subsets of `f2fs:*` while running mount, file create/unlink/rename, buffered and direct I/O, fsync, GC, checkpoint, discard, compression, bmap/fiemap, and shutdown tests. xfstests-style workloads provide the broadest signal because this header spans most F2FS subsystems.
