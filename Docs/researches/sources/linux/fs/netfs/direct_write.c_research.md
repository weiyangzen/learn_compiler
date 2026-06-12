# Research: sources/linux/fs/netfs/direct_write.c

## Purpose

`direct_write.c` implements unbuffered and direct netfs writes that bypass the page cache and local cache. It validates write permissions, invalidates affected cached folios, updates the netfs zero point, invalidates FS-Cache state, slices upload subrequests, serially dispatches them to avoid gaps on failure, supports retry, and completes synchronous or asynchronous kiocbs.

## Important APIs/Data Structures

- Exported APIs are `netfs_unbuffered_write_iter_locked()` and `netfs_unbuffered_write_iter()`.
- Internal helpers are `netfs_unbuffered_write_done()`, `netfs_unbuffered_write_collect()`, `netfs_unbuffered_write()`, and `netfs_unbuffered_write_async()`.
- Key structures include `struct netfs_io_request`, `struct netfs_io_stream`, `struct netfs_io_subrequest`, `struct netfs_inode`, `struct kiocb`, and `struct iov_iter`.
- Request origins distinguish `NETFS_DIO_WRITE` from `NETFS_UNBUFFERED_WRITE`, and the request uses `NETFS_RREQ_USE_IO_ITER` plus `NETFS_RREQ_UPLOAD_TO_SERVER`.

## Control Flow

`netfs_unbuffered_write_iter()` is the public wrapper. It rejects empty writes, starts direct-I/O serialization, runs generic write checks, removes file privileges, updates timestamps, waits for and invalidates page-cache folios in the target range, updates the zero point when extending beyond it, invalidates the FS-Cache cookie for DIO writes, and calls the locked helper.

The locked helper creates a write request at `ki_pos`, preserves a stable source iterator by extracting user-backed iterators when needed, records request length, sets upload flags, and either queues async work or calls `netfs_unbuffered_write()` synchronously. The async path stores the kiocb and returns `-EIOCBQUEUED`; the synchronous path returns transferred bytes or the request error.

`netfs_unbuffered_write()` begins DIO accounting for direct writes and then serially prepares and issues one subrequest at a time. It waits for each subrequest to complete before preparing the next so partial failures such as ENOSPC do not leave holes. On retry, it advances the iterator by any transferred amount, invokes the filesystem retry hook if present, resets flags and limits, and reissues or prepares the subrequest. Completion calls `netfs_unbuffered_write_done()`, which updates inode size, invalidates any mmap-created page-cache folios after DIO writes, ends DIO accounting, wakes waiters, completes async kiocbs, and clears subrequests.

## Dependencies

This file depends on netfs write request construction, `netfs_prepare_write()`, stream issue hooks, retry/reissue helpers, iterator extraction, FS-Cache invalidation, zero-point helpers, page-cache invalidation/writeback, generic write checks, DIO accounting, async workqueues, tracepoints, and statistics. It also calls `netfs_update_i_size()` from buffered write support.

## Integration Points

`netfs_file_write_iter()` in `buffered_write.c` dispatches here for direct or explicitly unbuffered netfs inodes. Filesystem netfs write operations provide stream preparation, issue, and optional retry callbacks. FS-Cache is invalidated before direct writes so later buffered reads do not consume stale cached data. The VFS direct-I/O counter coordinates against page-cache write paths and mmap interference.

## Risks

Writes are intentionally serialized by subrequest to avoid gaps after server-side failure; changing that can corrupt sparse or partially uploaded ranges. Async completion owns kiocb position and callback invocation, so request lifetime and iterator extraction must be exact. Page-cache invalidation before and after DIO must preserve dirty local folios while preventing stale buffered reads. Bounce-buffer/encryption/compression support is marked TODO, so transformations are not implemented here. `IOCB_NOWAIT` can return `-EAGAIN` when page-cache invalidation would block.

## Test/Build Signals

Runtime tests should cover direct and unbuffered writes, sync and async kiocbs, large writes split by server limits, retry after partial transfer, ENOSPC or server error short writes, `IOCB_NOWAIT`, mmap interference, page-cache invalidation, zero-point extension, FS-Cache invalidation, and DIO accounting. Tracepoints for DIO/unbuffered write, subrequest submit/retry/failure, and write completion are important signals.
