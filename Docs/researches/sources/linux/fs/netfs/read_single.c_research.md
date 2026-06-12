# Research: sources/linux/fs/netfs/read_single.c

## Purpose
`read_single.c` supports synchronous reads of monolithic netfs objects such as AFS directories. It reads a whole object through one logical subrequest, optionally using FS-Cache, and marks the inode dirty for later cache population when data came from the server.

## Important APIs/Data Structures
- Exports `netfs_single_mark_inode_dirty()` and `netfs_read_single()`.
- Internal helpers begin cache read resources, choose cache/server source, dispatch the single subrequest, and perform cache reads.
- Uses `struct netfs_io_request`, `struct netfs_io_subrequest`, `struct netfs_inode`, `netfs_cache_resources`, and `NETFS_ICTX_SINGLE_NO_UPLOAD`.

## Control Flow
`netfs_read_single()` allocates a `NETFS_READ_SINGLE` request, begins a cache read if possible, records the caller iterator, dispatches exactly one subrequest, waits synchronously for read collection, and drops the request. Dispatch queues the subrequest, lets cache ops decide whether it can read from cache, otherwise calls netfs `prepare_read()` and `issue_read()`. If data was downloaded and cache resources are valid, final assessment marks the inode dirty so writeback can store the object.

## Dependencies
Depends on FS-Cache operation begin/read support, netfs request allocation and read collection, task I/O accounting, filesystem read callbacks, and inode dirty/writeback pin helpers.

## Integration Points
Used by netfs clients with single-object semantics rather than normal pagecache readahead. It shares read collector and writeback machinery with ordinary netfs I/O, especially cache population through dirty inode marking.

## Risks
Only one subrequest is permitted; filesystem callbacks must not assume normal multipage pagecache splitting. Cache-only objects with no enabled cache are not marked dirty. `netfs_read_single()` treats only `-ENOMEM`, `-EINTR`, and `-ERESTARTSYS` from cache begin as immediate cleanup errors; other cache-unavailable results continue through server read.

## Test/Build Signals
Runtime signals include `netfs_n_rh_read_single`, cache read/download counters, inode dirty state after downloaded cached reads, and correct synchronous return of bytes or error from `netfs_wait_for_read()`.
