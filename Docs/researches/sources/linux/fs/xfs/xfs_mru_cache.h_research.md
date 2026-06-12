# Research: sources/linux/fs/xfs/xfs_mru_cache.h

## Purpose
`xfs_mru_cache.h` exposes a small timed most-recently-used cache abstraction used by XFS clients that need keyed objects to expire after a period of inactivity.

## Important APIs/Data Structures
`struct xfs_mru_cache` is opaque to callers. `struct xfs_mru_cache_elem` is embedded in client-owned objects and contains a `list_head` plus an unsigned long key. `xfs_mru_cache_free_func_t` is the client callback invoked when the cache frees an element. Public operations are module init/uninit, create/destroy, insert/remove/delete, lookup, and `xfs_mru_cache_done` to release the lock held after successful lookup.

## Control Flow
Clients initialize the global workqueue with `xfs_mru_cache_init`, create a cache with a lifetime and group count, insert keyed elements, and either remove them explicitly or let the delayed reaper call the free callback after inactivity. A successful lookup returns the element with the cache lock still held; the caller must finish any non-sleeping inspection/update and call `xfs_mru_cache_done`.

## Dependencies
The API depends on Linux list primitives and the implementation's radix-tree and delayed-work mechanisms. It is included directly by `xfs_mru_cache.c` and by cache consumers elsewhere in XFS.

## Integration Points
The mount structure in `xfs_mount.h` has `m_filestream`, a per-mount filestream cache pointer using this abstraction. Lifecycle users must coordinate global init/uninit with XFS module setup/teardown and per-cache create/destroy with mount lifecycle.

## Risks
The lookup contract is unusual because it returns with an internal spinlock held. Callers must not sleep or call into code that can recurse into the cache before `xfs_mru_cache_done`. Elements should not be inserted multiple times because the list node would corrupt the internal lists.

## Test/Build Signals
Build signals include type checking of the free callback and callers observing the opaque cache boundary. Runtime tests should cover insert/lookup touch behavior, explicit remove/delete, expiry via delayed work, failure cleanup via the callback, and lock release after lookup.
