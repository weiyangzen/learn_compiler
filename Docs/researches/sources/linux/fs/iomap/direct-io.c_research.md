# Research: sources/linux/fs/iomap/direct-io.c

## Purpose
This file implements iomap direct I/O submission and completion for filesystems that provide `struct iomap_ops`. It translates `kiocb` and `iov_iter` requests into bios over mapped extents, handles holes/unwritten/inline extents, and centralizes synchronous, asynchronous, polled, atomic, bounce-buffered, and data-sync direct I/O behavior.

## Important APIs and Data Structures
The main public entry points are `__iomap_dio_rw`, `iomap_dio_rw`, `iomap_dio_complete`, and `iomap_dio_bio_end_io`. `struct iomap_dio` tracks the `kiocb`, optional `iomap_dio_ops`, i_size snapshot, submitted byte count, refcount, error state, completion flags, and either submission wait state or async work. Private flags such as `IOMAP_DIO_COMP_WORK`, `IOMAP_DIO_NEED_SYNC`, `IOMAP_DIO_WRITE`, and `IOMAP_DIO_USER_BACKED` control completion context, cache invalidation, write-through syncing, and page ownership.

## Control Flow
`__iomap_dio_rw` validates request length, initializes `iomap_iter`, invalidates page cache for writes, waits for dirty cache before reads, starts direct I/O accounting, and loops through `iomap_iter`. Each mapping is handled by `iomap_dio_iter`, which routes holes/unwritten extents to zero-fill for reads or bio submission for writes, mapped extents to bio submission, and inline data to copy helpers. Bio completions drop references through `iomap_dio_bio_end_io`; the last completion either wakes a synchronous waiter, queues work, or completes inline. Final completion updates `ki_pos`, calls filesystem `end_io`, reports fs errors, invalidates cache after writes, and performs `generic_write_sync` if needed.

## Dependencies
The code depends on block bio APIs, fscrypt bio context setup, blk-crypto submission, iomap iteration, `internal.h` helpers, tracepoints in `trace.h`, fserror reporting, and VFS direct-I/O helpers such as `inode_dio_begin/end` and `kiocb_invalidate_pages`.

## Integration Points
Filesystems call `iomap_dio_rw` or `__iomap_dio_rw` from file operations and provide `iomap_ops` plus optional `iomap_dio_ops` for bio allocation/submission/end_io. `iomap_finish_ioend_direct` links this file to `ioend.c` for direct I/O completion through iomap ioends.

## Risks
Correctness is sensitive to page-cache invalidation races, partial direct I/O retry semantics, unwritten/shared extent completion, i_size extension requiring process context, and single-bio requirements for atomic writes. Polled I/O is deliberately disabled once multiple bios or deferred completion are required.

## Test and Build Signals
Build coverage requires `CONFIG_BLOCK` and filesystems using iomap direct I/O. Runtime signals include tracepoints `iomap_dio_rw_begin`, `iomap_dio_rw_queued`, `iomap_dio_invalidate_fail`, and `iomap_dio_complete`, plus tests for direct reads/writes across holes, unwritten extents, EOF extension, DIO fallback, NOWAIT, O_DSYNC, and atomic write paths.
