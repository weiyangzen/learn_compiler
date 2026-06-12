# Research: sources/linux/fs/netfs/fscache_main.c

## Purpose
`fscache_main.c` initializes and tears down the FS-Cache frontend inside netfs, exports FS-Cache tracepoints, creates the FS-Cache workqueue and cookie slab, and provides the stable architecture-independent hash used for volume/cookie keys.

## Important APIs/Data Structures
- Exports tracepoints `fscache_access_cache`, `fscache_access_volume`, and `fscache_access`.
- Exports global `struct workqueue_struct *fscache_wq`.
- Provides `fscache_hash()`, `fscache_init()`, and `fscache_exit()`.
- Uses `fscache_cookie_jar` allocated here and consumed by `fscache_cookie.c`.

## Control Flow
`fscache_hash()` consumes little-endian 32-bit words with a small rotate/mix function and folds the result through `__hash_32`; callers must pass padded data. `fscache_init()` allocates an unbound/freezable workqueue, initializes proc entries, creates the cookie cache, and announces load. Failure unwinds in reverse order. `fscache_exit()` destroys the cookie slab, removes proc entries, shuts down the cookie LRU timer, destroys the workqueue, and logs unload.

## Dependencies
Depends on `internal.h`, trace event definitions, kernel workqueues, slab caches, proc initialization in `fscache_proc.c`, and cookie state owned by `fscache_cookie.c`.

## Integration Points
Called from `netfs_init()` in `main.c` when FS-Cache is configured. The hash function is used by volume and cookie acquisition paths and must remain stable for on-disk cache metadata compatibility. `fscache_wq` is used by cookie and volume workers.

## Risks
Hash stability is a compatibility contract; changing it can make cached objects unreachable or collide differently. Exit order is subtle because workqueue users and the LRU timer must not outlive their backing slabs. Timer shutdown occurs after proc cleanup and slab destruction in this file; callers rely on no queued cookie work remaining at module unload.

## Test/Build Signals
`CONFIG_FSCACHE` controls compilation through `internal.h` declarations. Build signals include tracepoint generation with `CREATE_TRACE_POINTS`. Runtime signals include `FS-Cache loaded/unloaded` notices, successful `/proc/fs/netfs` FS-Cache entries, and absence of pending work/timer warnings on unload.
