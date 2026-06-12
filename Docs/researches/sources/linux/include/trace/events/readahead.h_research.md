# Research: sources/linux/include/trace/events/readahead.h

## Purpose
Defines the `readahead` trace system for page-cache readahead decisions and operations.

## Important APIs/Data Structures
`page_cache_ra_unbounded`, `page_cache_ra_order`, and the `page_cache_ra_op` class backing `page_cache_sync_ra` and `page_cache_async_ra`. Data includes `struct readahead_control`, file/inode/mapping state, index, request size, async size, order, and lookahead values.

## Control Flow
Filemap/readahead code emits events when unbounded or ordered readahead is calculated and when sync/async readahead operations are issued. Trace assignments snapshot the index window and inode identity.

## Dependencies
Includes `linux/types.h`, `linux/tracepoint.h`, `linux/mm.h`, `linux/fs.h`, and `linux/pagemap.h`.

## Integration Points
The events help filesystem and VM developers diagnose read-ahead sizing, async expansion, and page-cache population behavior under the `readahead` namespace.

## Risks
Inode and file offsets expose access patterns. Readahead state is workload-sensitive and can be misinterpreted without cache-hit context. High file-read activity can produce many events.

## Test/Build Signals
Build validates filemap/readahead type visibility. Runtime signals are sync/async readahead traces during sequential file reads and ordered/unbounded events when those paths are exercised.
