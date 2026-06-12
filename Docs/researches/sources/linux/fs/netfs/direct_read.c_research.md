# Research: sources/linux/fs/netfs/direct_read.c

## Purpose

`direct_read.c` implements unbuffered and direct netfs reads that bypass both the page cache and the local disk cache. It allocates a netfs read request, extracts or preserves the destination iterator, slices the operation according to server limits, dispatches server read subrequests, and supports synchronous or asynchronous completion.

## Important APIs/Data Structures

- Exported APIs are `netfs_unbuffered_read_iter_locked()` and `netfs_unbuffered_read_iter()`.
- Internal helpers are `netfs_prepare_dio_read_iterator()`, `netfs_dispatch_unbuffered_reads()`, and `netfs_unbuffered_read()`.
- Key structures include `struct netfs_io_request`, `struct netfs_io_subrequest`, `struct netfs_io_stream`, `struct kiocb`, and `struct iov_iter`.
- Request origins distinguish `NETFS_DIO_READ` from `NETFS_UNBUFFERED_READ`.

## Control Flow

The unlocked public helper checks for an empty iterator, starts direct-I/O serialization with `netfs_start_io_direct()`, calls the locked helper, and ends serialization. The locked helper first waits for conflicting writes with `kiocb_write_and_wait()`, updates access time, allocates a netfs request, traces it, and prepares a stable destination iterator. User-backed iterators are extracted into bvec-backed request state because asynchronous completion may outlive the caller's iterator; non-user iterators are copied and advanced immediately.

`netfs_unbuffered_read()` validates the request length, begins DIO accounting through `inode_dio_begin()`, and dispatches unbuffered server reads. `netfs_dispatch_unbuffered_reads()` repeatedly allocates subrequests, assigns `NETFS_DOWNLOAD_FROM_SERVER`, queues them on the request stream, lets the filesystem prepare the read if a hook exists, trims the iterator by request size and segment limits, sets `NETFS_RREQ_ALL_QUEUED` when complete, and calls the filesystem `issue_read()` hook. Synchronous calls wait for read completion; asynchronous calls return `-EIOCBQUEUED`.

## Dependencies

The file depends on netfs request/subrequest allocation, read queueing from `buffered_read.c`, iterator limiting/extraction, read waiting, pause/failure flags, tracepoints, and statistics. VFS dependencies include direct-I/O accounting, `kiocb_write_and_wait()`, `file_accessed()`, iov iterator APIs, memory management, and page-cache headers for coordination.

## Integration Points

`netfs_file_read_iter()` in `buffered_read.c` dispatches here for `IOCB_DIRECT` or `NETFS_ICTX_UNBUFFERED`. Filesystem netfs operations must provide `issue_read()` and may provide `prepare_read()` to trim or annotate subrequests. The completion path integrates with the shared netfs read collector, which is responsible for ending DIO accounting and completing async kiocbs.

## Risks

Asynchronous user iterators must be extracted and pinned/unpinned correctly; otherwise completion can use invalid user memory. The collector is expected to call `inode_dio_end()`, so adding early cleanup in this file would break DIO accounting. Zero-length request handling is guarded as an error inside `netfs_unbuffered_read()`. Bounce-buffer support is marked TODO, so filesystems requiring encrypted/compressed direct reads need additional handling elsewhere or cannot rely on transformed direct reads here.

## Test/Build Signals

Runtime signals include direct and unbuffered reads with sync and async kiocbs, user-backed and kernel-backed iterators, large reads split by server size and segment limits, write/read exclusion through `kiocb_write_and_wait()`, short iterator extraction, and error paths for allocation failure or filesystem `prepare_read()` failure. Tracepoints for DIO read and subrequest preparation/limiting are useful validation signals.
