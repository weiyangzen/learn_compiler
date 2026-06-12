# Research: sources/linux/fs/netfs/buffered_read.c

## Purpose

`buffered_read.c` implements high-level netfs buffered read helpers for page-cache reads, readahead, read-for-write prefetch, and generic read iterator dispatch. It slices read requests between server, local cache, and zero-fill sources while managing rolling buffers, folios, subrequests, and completion collection.

## Important APIs/Data Structures

- Exported APIs are `netfs_readahead()`, `netfs_read_folio()`, `netfs_write_begin()`, `netfs_prefetch_for_write()`, `netfs_buffered_read_iter()`, and `netfs_file_read_iter()`.
- Core structures include `struct netfs_io_request`, `struct netfs_io_subrequest`, `struct netfs_inode`, `struct netfs_cache_resources`, `struct readahead_control`, `struct folio`, and rolling-buffer state inside the request.
- Important helper hooks are `rreq->netfs_ops->expand_readahead`, `prepare_read`, and `issue_read`, plus cache resource hooks `expand_readahead`, `prepare_read`, and `read`.
- Subrequest sources include `NETFS_DOWNLOAD_FROM_SERVER`, `NETFS_READ_FROM_CACHE`, and `NETFS_FILL_WITH_ZEROES`.

## Control Flow

Readahead allocates a request, starts a cache read operation, optionally expands the requested range through cache and netfs hooks, initializes the rolling buffer, and calls `netfs_read_to_pagecache()`. That function allocates subrequests, asks the cache whether each slice is cache-backed or server-backed, trims around the zero point and server request limits, prepares an iterator over the rolling buffer, marks the request all-queued when complete, and dispatches each subrequest to either the netfs, cache, or zero-fill path.

Single-folio reads wait for writeback, divert dirty partially written folios to `netfs_read_gaps()`, otherwise create a request with a single-folio rolling buffer and wait for completion. `netfs_read_gaps()` builds a bvec layout that reads only clean gaps while discarding already dirty streaming-write ranges into a sink folio, then marks the original folio uptodate after success.

`netfs_write_begin()` is the older read-for-write helper. It grabs and locks the target folio, lets the filesystem resolve write conflicts through `check_write_begin`, skips reads for full or beyond-EOF writes when possible, otherwise reads the folio before returning it locked. `netfs_prefetch_for_write()` is the newer preload helper used by buffered writes when local cache or content transformation requires read-modify-write.

`netfs_buffered_read_iter()` wraps `filemap_read()` in netfs read serialization and rejects direct/unbuffered contexts. `netfs_file_read_iter()` chooses between unbuffered/direct and buffered helpers based on `IOCB_DIRECT` and `NETFS_ICTX_UNBUFFERED`.

## Dependencies

The file depends on netfs request allocation, subrequest allocation, read collection, cancellation, waiting, rolling buffer, iterator limiting, cache operation, tracepoint, and statistic helpers declared through `internal.h`. It also uses Linux page-cache, readahead, folio, iov iterator, task I/O accounting, fscache begin-read, and VFS filemap infrastructure.

## Integration Points

Filesystem address-space operations can install `netfs_readahead()` and `netfs_read_folio()`. Filesystem write paths can call `netfs_prefetch_for_write()` or the deprecated `netfs_write_begin()`. Generic netfs file operations use `netfs_file_read_iter()` as a read iterator that automatically chooses buffered or unbuffered I/O. FS-Cache integrates through `fscache_begin_read_operation()` and cache resource callbacks.

## Risks

Request slicing must make forward progress; zero-length server reads are treated as a serious error. Rolling-buffer loading from readahead must run in the issuing thread and must keep folio references balanced. Dirty streaming-write folio gap reads are delicate because the file must preserve dirty ranges while filling only clean gaps. Cache/server zero-point handling can produce stale data or missing zero-fill if request lengths are trimmed incorrectly. `IOCB_NOIO`/`IOCB_NOWAIT` semantics are delegated mostly to `filemap_read()` and surrounding locks, so callers must use the correct iterator helper.

## Test/Build Signals

Build coverage requires `CONFIG_NETFS_SUPPORT` and combinations with and without `CONFIG_FSCACHE`. Runtime signals include filesystem readahead, single folio read, partial EOF reads, sparse/zero-filled reads, local cache hits and misses, dirty streaming-write gap fills, direct-vs-buffered read dispatch, and fault-injection for allocation failure and interrupted cache begin operations. Tracepoints and `NETFS_STATS` counters such as read, download, zero-fill, and write-begin counters are useful validation signals.
