# Research: sources/linux/fs/coda/coda_cache.h

## Purpose
This header declares Coda minicache operations for permission caching and inode-child invalidation.

## Important APIs/Data Structures
- `coda_cache_enter()` records a successful permission mask for an inode.
- `coda_cache_clear_inode()` invalidates one inode's cached permissions.
- `coda_cache_clear_all()` invalidates all cached permissions for a superblock context.
- `coda_cache_check()` tests whether a permission mask is cached.
- `coda_flag_inode_children()` marks children of a directory inode with a Coda invalidation flag.

## Control Flow
The header exposes the cache lifecycle used by permission checks: check first, call Venus on miss, enter on success, and clear when Venus or inode state invalidates cached permissions. Child flagging is used after server/cache-manager invalidations so later dentry or inode revalidation can drop stale state.

## Dependencies
This header relies on forward-visible kernel `struct inode` and `struct super_block` definitions from files that include it. The concrete implementation is in `cache.c` and uses Coda inode-private state from `coda_fs_i.h`.

## Integration Points
`dir.c` includes this header for permission and revalidation behavior. Downcall and attribute invalidation paths use these declarations to propagate Coda cache invalidations.

## Risks
Callers must pass Coda inodes; the implementation assumes `ITOC(inode)` is valid. Permission masks must use the same MAY_* bits expected by `dir.c`, or cache hits will be incorrect. Child flagging only marks stale state; actual removal depends on later dentry/inode revalidation.

## Test/Build Signals
Build signals include successful inclusion from Coda directory and downcall code. Runtime tests should verify permission cache hits/misses, per-inode and global invalidation, and child invalidation propagation.
