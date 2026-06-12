# Research: sources/linux/fs/iomap/iter.c

## Purpose
This file implements the generic iomap range iterator used by direct I/O, buffered I/O, FIEMAP, seek, swapfile activation, and other iomap consumers. It standardizes the contract between callers and filesystem `iomap_ops`.

## Important APIs and Data Structures
The public APIs are `iomap_iter` and `iomap_iter_advance`. The key structure is `struct iomap_iter`, which carries inode, current position, remaining length, operation flags, destination `iomap`, optional `srcmap`, caller status, and start position for `iomap_end`. The file also handles `IOMAP_F_FOLIO_BATCH` cleanup through `iomap_iter_reset_iomap`.

## Control Flow
Callers initialize an iterator and loop while `iomap_iter` returns positive. On the first call or after reset, the iterator calls `ops->iomap_begin`, records the current mapping, validates basic invariants, and emits tracepoints. On subsequent calls, it computes how far the caller advanced, invokes optional `ops->iomap_end`, interprets `iter->status`, and decides whether to stop, continue, or propagate an error. `iomap_iter_advance` moves `pos` and reduces `len`, rejecting advances beyond the current trimmed mapping length.

## Dependencies
This file depends on `linux/iomap.h`, filesystem-provided `struct iomap_ops`, folio batch APIs when `IOMAP_F_FOLIO_BATCH` is set, and tracepoints from `trace.h`.

## Integration Points
Every iomap consumer uses this file as the central range-walking primitive. Filesystems integrate by implementing `iomap_begin` and optionally `iomap_end`; callers communicate completion or errors by updating `iter->status`.

## Risks
The iterator contract is strict: failing to advance, setting a positive status, returning stale maps, or producing zero-length/invalid iomaps can stall loops or trigger warnings. `iomap_end` receives both original and advanced lengths, so off-by-one accounting here can corrupt filesystem post-processing.

## Test and Build Signals
Tracepoints `iomap_iter`, `iomap_iter_dstmap`, and `iomap_iter_srcmap` show iterator progress. Tests should cover short advances, errors after partial progress, stale mappings, folio-batch cleanup, and operations with and without `iomap_end`.
