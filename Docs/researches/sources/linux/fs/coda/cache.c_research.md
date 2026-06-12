# Research: sources/linux/fs/coda/cache.c

## Purpose
This file implements Coda's small in-kernel permission cache and helpers for marking child inodes/dentries stale after Venus downcalls or directory invalidation events.

## Important APIs/Data Structures
- `permission_epoch` is a global atomic generation counter for invalidating all cached permissions.
- `coda_cache_enter()` records permissions granted for the current fsuid on an inode.
- `coda_cache_check()` tests whether the requested mask is already cached for the current fsuid and current epoch.
- `coda_cache_clear_inode()` invalidates one inode's cached permission epoch.
- `coda_cache_clear_all()` increments the global epoch.
- `coda_flag_inode_children()` flags children of a directory inode and shrinks its dcache subtree.

## Control Flow
Permission caching stores a mask, fsuid, and epoch in `struct coda_inode_info` under `c_lock`. A new fsuid replaces the cached mask; the same fsuid ORs in additional permissions. Checks require all requested mask bits, matching fsuid, and matching epoch. Full-cache invalidation is O(1) by incrementing `permission_epoch`.

Child invalidation finds a directory alias dentry, flags positive child inodes under dentry locking and RCU read-side protection, shrinks the parent dcache, and drops the alias reference.

## Dependencies
The file depends on `coda_fs_i.h` via `coda_linux.h` for inode-private fields, `coda_cache.h` for declarations, VFS dentry/inode APIs, current fsuid credentials, atomic counters, spinlocks, and dcache shrink helpers.

## Integration Points
`dir.c` uses `coda_cache_check()` and `coda_cache_enter()` in permission checks and calls child-flag helpers during dentry and inode revalidation. Venus downcall handling can clear caches and flag children through the declarations in `coda_cache.h`.

## Risks
The permission cache is keyed only by fsuid and mask, so epoch invalidation is essential after server-side changes. Child flagging intentionally ignores negative dentries and only flags positive inode children. It uses an alias dentry, so directories without an alias cannot have children flagged through this path.

## Test/Build Signals
Runtime tests should cover repeated permission checks for the same fsuid, fsuid changes, per-inode invalidation, global invalidation, and child dentry purging after flags. Build coverage comes from Coda directory permission and downcall paths.
