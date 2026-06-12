# Research: sources/linux/fs/nfs/cache_lib.c

## Purpose
`cache_lib.c` contains shared helper routines for NFS client caches. It runs userspace cache upcalls, supports deferred cache requests that wait for an upcall response, and registers/unregisters NFS cache details in rpc_pipefs either per superblock or per network namespace.

## Important APIs/Data Structures
- `nfs_cache_upcall()` invokes the configured helper, defaulting to `/sbin/nfs_cache_getent`, with cache name and entry name arguments.
- `nfs_cache_defer_req_alloc()`, `nfs_cache_defer_req_put()`, and `nfs_cache_wait_for_upcall()` manage deferred request state, completion, and reference counting.
- `nfs_cache_register_net()` and `nfs_cache_unregister_net()` initialize/destroy `struct cache_detail` and hook it into the current net namespace's rpc_pipefs mount when available.
- `nfs_cache_register_sb()` and `nfs_cache_unregister_sb()` register a cache under a specific rpc_pipefs superblock's `cache` dentry.
- Module parameters `cache_getent` and `cache_getent_timeout` control helper path and wait timeout.

## Control Flow
1. A cache miss may allocate `struct nfs_cache_defer_req`; its embedded `cache_req.defer` callback points to `nfs_dns_cache_defer()`.
2. When the cache layer defers the request, `nfs_dns_cache_defer()` initializes the deferred request's revisit callback and takes an extra reference.
3. Userspace is invoked through `nfs_cache_upcall()`, and the waiter calls `nfs_cache_wait_for_upcall()`.
4. When the cache entry is revisited, `nfs_dns_cache_revisit()` completes the waiter and drops the deferred reference.
5. Register paths initialize cache metadata and create pipefs cache entries; unregister paths remove pipefs entries and destroy the cache detail.

## Dependencies
- Kernel usermode helper API `call_usermodehelper()`.
- SUNRPC cache and rpc_pipefs APIs: `sunrpc_init_cache_detail()`, `sunrpc_cache_register_pipefs()`, `sunrpc_cache_unregister_pipefs()`, and `sunrpc_destroy_cache_detail()`.
- Network namespace rpc_pipefs lookup through `rpc_get_sb_net()` and `rpc_put_sb_net()`.
- Completion and refcount primitives for deferred waiters.

## Integration Points
- Used by NFS client cache implementations, including DNS or identity-like caches, to share upcall/defer behavior.
- Exposes pipefs cache files below the `cache` directory for userspace cache management.
- Module parameters allow administrators to disable or alter the helper at runtime.

## Risks
- If `call_usermodehelper()` returns `-ENOENT` or `-EACCES`, the helper path is cleared, disabling further upcalls until reconfigured.
- `nfs_cache_wait_for_upcall()` only reports timeout; callers must release deferred references and decide how to handle unresolved cache entries.
- `nfs_cache_register_net()` does nothing when rpc_pipefs is not mounted, so code must tolerate delayed pipefs availability.
- The helper environment and path are fixed and privileged; misconfiguration can break cache population globally for the module.

## Test/Build Signals
- Build coverage is part of the NFS client and SUNRPC cache stack.
- Tests should verify successful helper invocation, disabling behavior on missing helper, deferred completion, timeout handling, and register/unregister against mounted and unmounted rpc_pipefs.
