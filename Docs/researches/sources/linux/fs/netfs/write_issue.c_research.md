# Research: sources/linux/fs/netfs/write_issue.c

## Purpose
`write_issue.c` is the high-level writeback and writethrough issuer for netfs. It constructs write requests, overlays folios onto upload/cache streams, dispatches subrequests, and supports monolithic single-object writeback.

## Important APIs/Data Structures
- Exports `netfs_prepare_write_failed()`, `netfs_writepages()`, and `netfs_writeback_single()`.
- Provides `netfs_create_write_req()`, `netfs_prepare_write()`, `netfs_reissue_write()`, `netfs_issue_write()`, `netfs_advance_write()`, `netfs_begin_writethrough()`, `netfs_advance_writethrough()`, and `netfs_end_writethrough()`.
- Uses `struct netfs_io_request`, `struct netfs_io_stream`, `struct netfs_io_subrequest`, `struct writeback_control`, rolling buffers, netfs folio private state, and FS-Cache resources.

## Control Flow
Request creation allocates a netfs request, optionally begins cache write resources, initializes a rolling buffer, and configures upload and cache streams. Writeback locks the inode writeback mutex, obtains dirty folios through `writeback_iter()`, starts upload if needed, and calls `netfs_write_folio()` to attach folios and advance one or both streams. `netfs_advance_write()` creates or extends subrequests until negotiated size/segment/EOF boundaries force dispatch. End issue sets `ALL_QUEUED`, flushes pending constructs, and wakes the collector if no subrequests exist. Writethrough reuses the pagecache folio path but coordinates with copied bytes and a cached folio ref. Single-object writeback iterates a folio_queue iterator and writes folios without normal pagecache dirty iteration.

## Dependencies
Depends on write collectors, retry reissue APIs, rolling buffer helpers, FS-Cache write operations, filesystem `prepare_write`, `issue_write`, and `begin_writeback` callbacks, folio private metadata, and writeback control APIs.

## Integration Points
Filesystems call `netfs_writepages()` from address_space writeback, writethrough helpers from buffered write paths, and `netfs_writeback_single()` for monolithic cached objects. Cache copy paths in `read_pgpriv2.c` create `NETFS_PGPRIV2_COPY_TO_CACHE` write requests through this file.

## Risks
Source contains duplicated declarations/lines (`size_t fsize...` in `netfs_write_folio()`) and duplicated `netfs_end_issue_write(wreq);` in `netfs_end_writethrough()`, both important source-quality/build signals. Stream overlay logic is complex: wrong group handling, EOF trimming, cache-only folios, or iterator advancement can lose data or mark writeback complete too early. `netfs_writeback_single()` appears to call `begin_writeback()` only if `__test_and_set_bit()` returns true, which may be suspicious because the first set normally returns false.

## Test/Build Signals
Build should catch duplicated declarations if compiled as-is. Runtime validation should cover normal writeback, wrong-group redirty, copy-to-cache folios, writethrough partial-page updates, cache-disabled writeback, single-object writeback, and writeback lock skip/wait counters.
