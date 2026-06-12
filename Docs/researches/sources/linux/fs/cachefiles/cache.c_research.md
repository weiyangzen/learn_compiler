# Research: sources/linux/fs/cachefiles/cache.c

## Purpose
`cache.c` manages the high-level lifecycle of a CacheFiles cache instance. It brings a cache online, validates and records backing filesystem properties, computes culling thresholds, registers with FS-Cache, checks free space, and withdraws active objects and volumes during unbind.

## Important APIs and Data Structures
The public functions are `cachefiles_add_cache()`, `cachefiles_has_space()`, and `cachefiles_withdraw_cache()`. They operate on `struct cachefiles_cache`, especially mount/root directory fields, `store`, `graveyard`, culling thresholds, block size fields, `CACHEFILES_READY`, `CACHEFILES_CULLING`, and active object/volume lists.

## Control Flow
`cachefiles_add_cache()` acquires an FS-Cache cache cookie, obtains security credentials, resolves the configured cache root with `kern_path()`, rejects idmapped and read-only mounts, validates required backing filesystem operations, derives security context from the root, reads statfs data, calculates file/block free-space thresholds, creates or opens the `cache` and `graveyard` directories, and calls `fscache_add_cache()`.

`cachefiles_has_space()` calls `vfs_statfs()`, subtracts pending writes, applies requested file/block reservations, and compares remaining counts against stop, cull, and run thresholds. It sets or clears `CACHEFILES_CULLING` and wakes the daemon when state changes.

`cachefiles_withdraw_cache()` withdraws the FS-Cache cache, withdraws volumes, withdraws active cookies, waits for objects, syncs the backing filesystem, and relinquishes the FS-Cache cache.

## Dependencies
The file depends on VFS path/statfs/sync operations, security override helpers from `security.c`, directory helpers from `namei.c`, FS-Cache cache and volume APIs, and CacheFiles object reference helpers from `interface.c`.

## Integration Points
Daemon `bind` calls `cachefiles_add_cache()`. FS-Cache calls into registered `cachefiles_cache_ops` only after this file has successfully registered the cache. Space checks are used by directory creation, object creation, and write preparation. Withdrawal is called by daemon unbind/release.

## Risks
The backing filesystem feature checks are strict because CacheFiles depends on tmpfiles, xattrs, directory operations, statfs, sync, and page-sized-or-smaller blocks. Incorrect threshold calculations can either overfill the cache or trigger needless culling. Withdrawal must avoid list races while FS-Cache users still hold volume or cookie accesses.

## Test and Build Signals
Signals include successful `bind` through cachefilesd, creation of `cache` and `graveyard` directories, correct culling state reported by daemon reads, FS-Cache registration logs, and clean unbind without leaked objects. Low-space tests should show no-write/no-create counters and daemon poll wakeups.
