# Research: sources/linux/fs/netfs/write_collect.c

## Purpose
`write_collect.c` collects write subrequest completions across parallel streams, finishes folio writeback or copy-to-cache markers, handles retry decisions, reports final I/O completion, and propagates cache/write errors.

## Important APIs/Data Structures
- Provides `netfs_folio_written_back()`, `netfs_write_collection()`, `netfs_write_collection_worker()`, and `netfs_write_subrequest_terminated()`.
- Uses stream note bits such as `HIT_PENDING`, `NEED_REASSESS`, `MADE_PROGRESS`, `NEED_UNLOCK`, `NEED_RETRY`, and `SAW_FAILURE`.
- Operates on two `NR_IO_STREAMS` streams: upload-to-server and write-to-cache.

## Control Flow
The collector scans active streams, stops at in-progress front subrequests, advances each stream's collected position, detects failures/short writes, removes consumed subrequests, and computes the minimum collected point across streams. When pagecache writeback/copy-to-cache origins need unlocking, it clears folio private/writeback state up to the collected point. Retry requests call `netfs_retry_writes()`. Completion waits for all streams to be queued and empty, sets transferred bytes, invalidates cache on cache stream failure if the netfs provides a hook, wakes request waiters, completes async iocbs, and clears subrequests. Termination records transferred bytes or errors and clears in-progress state.

## Dependencies
Depends on folio/pagecache writeback APIs, `write_retry.c`, `read_pgpriv2.c` for deprecated copy unlock, netfs group refcounting, tracepoints, mapping error reporting, and filesystem/cache write callbacks.

## Integration Points
`objects.c` assigns this collector to write origins. `write_issue.c` and cache backends call `netfs_write_subrequest_terminated()` when asynchronous writes finish. Filesystem writeback and writethrough wait paths rely on `netfs_write_collection()`.

## Risks
Source contains a duplicated `if (front->start + front->transferred > stream->collected_to) {` line, indicating a likely build-breaking source duplication. Multi-stream collection is sensitive to gaps and the minimum collected point; cache failure is tolerated differently from server failure. Folio private metadata cleanup must correctly release groups and clear special copy-to-cache markers.

## Test/Build Signals
Build should flag the duplicated conditional if compiled as-is. Runtime signals include write/upload/cache counters, mapping errors on upload failures, cache invalidation callback on cache stream failure, successful writeback completion of folios, and retry counters for short writes.
