# Research: sources/linux/fs/nfs/nfs42xattr.c

## Purpose

This file implements the client-side cache for NFSv4.2 user extended attributes. It stores per-inode xattr name/value entries and a special cached `listxattr` buffer, avoids allocating cache state for inodes that do not use xattrs, and registers shrinkers so cached xattr memory can be reclaimed under pressure.

## Important APIs and Data Structures

- `struct nfs4_xattr_cache` is attached to `NFS_I(inode)->xattr_cache` and owns hash buckets, the listxattr entry, LRU nodes, an entry count, and a kref.
- `struct nfs4_xattr_entry` stores one attribute name/value pair or one listxattr result, with kref, hash node, LRU node, optional externally allocated value, and parent bucket pointer.
- `struct nfs4_xattr_bucket` protects a hash bucket with a spinlock and has a `draining` flag used during cache discard.
- Public cache APIs are `nfs4_xattr_cache_get()`, `nfs4_xattr_cache_list()`, `nfs4_xattr_cache_add()`, `nfs4_xattr_cache_remove()`, `nfs4_xattr_cache_set_list()`, `nfs4_xattr_cache_zap()`, `nfs4_xattr_cache_init()`, and `nfs4_xattr_cache_exit()`.
- Global reclaim structures include `nfs4_xattr_cache_lru`, `nfs4_xattr_entry_lru`, `nfs4_xattr_large_entry_lru`, and three matching shrinkers.

## Control Flow

Lookup paths call `nfs4_xattr_get_cache(inode, 0)`, which returns a referenced cache only if the inode has a valid cache. `nfs4_xattr_cache_get()` then hashes the name, locks the bucket, references the entry if present, copies the value or returns the length, and drops entry/cache references. `nfs4_xattr_cache_list()` uses the cache's `listxattr_lock` instead of a hash bucket.

Add/update paths call `nfs4_xattr_get_cache(inode, 1)`. That helper first checks for an existing cache under `inode->i_lock`, unlinks invalid caches, and, if needed, performs optimistic allocation outside the lock before installing the new cache. `nfs4_xattr_cache_add()` allocates an entry, invalidates the listxattr cache, then inserts or replaces the entry in the hash bucket. `nfs4_xattr_cache_set_list()` creates an entry with no name and stores it in the special listxattr slot.

Invalidation uses `nfs4_xattr_cache_zap()` or the invalid-bit path inside `nfs4_xattr_get_cache()`. The cache is unlinked from the inode and LRU, marked as draining, all entries are removed from LRUs and hash buckets, and krefs are dropped. Shrinker scans isolate cache or entry objects with trylocks to avoid deadlock from inverted lock order, then dispose of isolated objects after leaving LRU callbacks.

## Dependencies

The cache depends on NFS inode state (`struct nfs_inode`, `NFS_INO_INVALID_XATTR`), kernel krefs, spinlocks, hash lists, `list_lru`, slab allocation, `kvmalloc()` for large values, xattr size constants from UAPI, and page-copy helpers used when caching values returned into RPC pages. Public declarations are exposed through `nfs4_fs.h` under `CONFIG_NFS_V4_2`.

## Integration Points

- `nfs42proc.c` adds successful `GETXATTR` replies to the cache and mutating xattr operations invalidate or replace related cache state.
- Inode eviction or broader NFS cache invalidation can call `nfs4_xattr_cache_zap()`.
- Module/client initialization must call `nfs4_xattr_cache_init()` to create the slab cache and register shrinkers; teardown calls `nfs4_xattr_cache_exit()`.
- The cache respects `NFS_INO_INVALID_XATTR`, so normal NFS attribute revalidation controls whether cache data may be used.

## Risks

The main risks are lifetime and lock-order mistakes. Entries live simultaneously in hash/listxattr structures and LRUs, so every removal path must remove from all discoverable structures before dropping the final kref. Shrinkers intentionally invert normal lock order with trylocks; returning the wrong LRU status or missing a kref drop can leak or prematurely free entries. The `ERR_PTR(-ESTALE)` listxattr sentinel prevents additions to a draining cache, so callers must preserve that convention. Large xattrs use external `kvmalloc()` storage and a separate large-entry LRU, creating different reclaim pressure than inline entries.

## Test/Build Signals

Build coverage requires `CONFIG_NFS_V4_2`. Runtime signals include cache hit/miss `dprintk()` messages under `NFSDBG_XATTRCACHE`, xattr syscall behavior over an NFSv4.2 server, memory pressure that exercises the three shrinkers, and inode invalidation/eviction paths. Good scenarios include repeated `getfattr` length probes, large xattr values over one page, `listxattr` caching, removal and replacement of attributes, and cache invalidation after remote changes.
