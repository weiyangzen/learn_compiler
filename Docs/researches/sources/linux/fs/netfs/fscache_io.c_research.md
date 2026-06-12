# Research: sources/linux/fs/netfs/fscache_io.c

## Purpose
`fscache_io.c` bridges netfs I/O requests to cache backend operations. It begins read/write/resize operations, waits for cookie states, writes pagecache data to cache storage, and clears cache-write folio markers.

## Important APIs/Data Structures
- Exports `fscache_wait_for_operation()`, `__fscache_begin_read_operation()`, `__fscache_begin_write_operation()`, `__fscache_clear_page_bits()`, `__fscache_write_to_cache()`, and `__fscache_resize_cookie()`.
- Uses `struct netfs_cache_resources` as the operation handle and `struct fscache_write_request` as async cache-write completion context.
- Important backend callbacks include `begin_operation`, `prepare_write`, `read`, `write`, `resize_cookie`, and `end_operation`.

## Control Flow
`fscache_begin_operation()` pins cookie access, waits through lookup/creation/invalidation/LRU states, initializes cache resources, and calls the backend `begin_operation()`. Read and write begin wrappers request parameter readiness. `fscache_wait_for_operation()` is the later wait path when resources are already attached. `__fscache_write_to_cache()` allocates a write context, begins a write operation, lets the backend adjust start/len with `prepare_write()`, builds an xarray iterator over pagecache, and dispatches `fscache_write()`. Completion clears PG_private_2 state when requested, runs the caller terminator, ends the cache operation, and frees the context. Resize performs a synchronous backend resize under an active write operation.

## Dependencies
Depends on `internal.h`, `<linux/fscache-cache.h>`, `<linux/uio.h>`, xarray-backed iterators, page/folio private bits, and cache backend operation tables.

## Integration Points
Used by higher-level netfs read/write paths when a cookie is valid. Cache backends implement resource methods. `read_single.c`, writeback paths, and FS-Cache wrappers depend on these routines to turn cookies into concrete cache I/O resources.

## Risks
Cookie state transitions and access reference release must be balanced on every failure path. `fscache_wait_for_operation()` blocks on wait vars and can stall if a backend never advances cookie state. Partial backend `prepare_write()` adjustment can leave page-bit clearing semantics subtle. Resize must remain serialized with netfs inode locking as the comment states.

## Test/Build Signals
Build requires FS-Cache symbols and backend operation definitions. Runtime validation comes from cache read/write success, resize counters, page private-bit cleanup, tracepoints, and `-ENOBUFS` fallback when cookies or caches are unavailable.
