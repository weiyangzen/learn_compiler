# Research: sources/linux/fs/nfs/cache_lib.h

## Purpose
`cache_lib.h` declares the small shared interface used by NFS client cache implementations. It defines deferred request state and exports helper functions for userspace cache upcalls and rpc_pipefs cache registration.

## Important APIs/Data Structures
- `struct nfs_cache_defer_req` embeds `struct cache_req`, `struct cache_deferred_req`, a completion, and a refcount. It is the bridge between SUNRPC cache deferral and an NFS-specific waiter.
- `nfs_cache_upcall()` runs the configured userspace resolver for a cache entry.
- `nfs_cache_defer_req_alloc()`, `nfs_cache_defer_req_put()`, and `nfs_cache_wait_for_upcall()` manage deferred request allocation, lifetime, and wait semantics.
- `nfs_cache_register_net()` / `nfs_cache_unregister_net()` and `nfs_cache_register_sb()` / `nfs_cache_unregister_sb()` declare per-net and per-superblock cache pipefs integration points.

## Control Flow
1. Cache code includes this header, allocates `nfs_cache_defer_req`, and passes the embedded `cache_req` into SUNRPC cache lookup paths.
2. If cache lookup defers, the implementation in `cache_lib.c` arranges completion on revisit.
3. The caller waits through `nfs_cache_wait_for_upcall()` and then releases the request with `nfs_cache_defer_req_put()`.
4. Cache owners register their `cache_detail` instances with rpc_pipefs using the net or superblock helper pair.

## Dependencies
- Linux completion and refcount APIs.
- SUNRPC cache definitions from `<linux/sunrpc/cache.h>`.
- `struct net`, `struct super_block`, and `struct cache_detail` supplied by kernel networking/VFS/SUNRPC headers.

## Integration Points
- Implemented by `cache_lib.c`.
- Intended for NFS client cache users that need common cache upcall and deferred request behavior.
- Registration helpers integrate NFS cache details with rpc_pipefs so userspace cache utilities can observe and fill entries.

## Risks
- The header has no include guard in the provided source, so repeated inclusion depends on existing include discipline.
- Lifetime correctness depends on callers pairing allocations and puts; the embedded deferred request can hold an extra reference until revisit.
- Consumers must understand that wait timeout and upcall failure are implementation-level outcomes, not hidden by the header interface.

## Test/Build Signals
- Compile users should validate that all declarations match `cache_lib.c`.
- Static checks should confirm every allocated `nfs_cache_defer_req` has matching put paths across success, timeout, and error cases.
