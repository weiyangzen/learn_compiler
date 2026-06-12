# Research: sources/linux/fs/nfs/dir.c

## Purpose
`dir.c` implements NFS directory behavior for the Linux VFS: directory open/close/read/seek/fsync operations, dentry revalidation, lookup and atomic open paths, directory mutation operations, silly-rename-aware unlink/rename handling, and the NFS access permission cache. It is the main bridge between generic VFS directory/namei operations and the protocol-specific `NFS_PROTO()` RPC operation table.

## Important APIs and Data Structures
The file exports `nfs_dir_operations`, `nfs_dir_aops`, `nfs_dentry_operations`, `nfs4_dentry_operations`, and VFS-facing helpers such as `nfs_lookup`, `nfs_atomic_open`, `nfs_atomic_open_v23`, `nfs_create`, `nfs_mkdir`, `nfs_rmdir`, `nfs_unlink`, `nfs_symlink`, `nfs_link`, `nfs_rename`, `nfs_permission`, and `nfs_may_open`.

Directory iteration is centered on `struct nfs_open_dir_context`, `struct nfs_readdir_descriptor`, `struct nfs_cache_array`, and `struct nfs_cache_array_entry`. The open context stores cookies, verifier bytes, EOF state, directory transfer size, cache hit/miss counters, and page-cache search position across `getdents` calls. The cache array is embedded in a folio and stores NFS directory cookies, inode numbers, copied names, dentry type, cache generation data, and ordered-cookie/EOF/full flags.

Dentry consistency uses `dentry->d_time` as a saved parent directory change verifier, with bit 0 reserved to mark entries validated under a delegation. Access checks use per-inode rbtrees of `struct nfs_access_entry`, an inode LRU, a global `nfs_access_lru_list`, `nfs_access_nr_entries`, and shrinker callbacks to bound memory use.

## Control Flow
Directory reads start at `nfs_readdir()`, which revalidates the mapping, snapshots the open directory context, chooses READDIRPLUS when cache-miss heuristics or mount options favor it, and loops through `readdir_search_pagecache()` plus `nfs_do_filldir()`. Cache misses can fall back to `uncached_readdir()` for server cookies no longer represented in the page cache. Filling calls `NFS_PROTO(inode)->readdir`, decodes entries through `NFS_PROTO(inode)->decode_dirent`, appends them to folio arrays, primes the dcache when READDIRPLUS supplies filehandles/attributes, and updates cookie verifiers.

Lookup validation flows through `nfs_lookup_revalidate()` or `nfs4_lookup_revalidate()`. They first wait for any unlink/rename block marker in `d_fsdata`, then check parent directory verifiers, cache invalidation flags, negative-dentry rules, delegation tags, and optional wire lookups. Positive dentries may be refreshed with `nfs_refresh_inode()`; failed verification marks directories for revalidation or returns stale/invalid results to the VFS.

Mutation operations are thin but careful wrappers over protocol methods. Create/mknod/mkdir call the corresponding `NFS_PROTO()` operation and drop dentries on ambiguous failures. Unlink may silly-rename busy files, otherwise it blocks dentry revalidation until server removal completes. Rename handles busy targets with silly rename, blocks target revalidation while replacing an inode, runs `nfs_async_rename()`, and updates dcache and inode invalidation state after completion.

Permission checks first avoid unnecessary wire calls where the server will enforce rights later, then use `nfs_do_access()` to consult or populate the credential-keyed access cache through `NFS_PROTO(inode)->access`. Execute checks also revalidate mode and call `execute_ok()`.

## Dependencies
The file depends heavily on NFS core headers (`internal.h`, `delegation.h`, `fscache.h`, `iostat.h`, `nfstrace.h`) and on VFS primitives for dentries, folios, inode invalidation, name lookup, locking, and shrinkers. Protocol operations are abstracted through `NFS_PROTO()` and `NFS_SERVER()`, including `lookup`, `open_context`, `create`, `remove`, `rename`, `access`, `readdir`, `decode_dirent`, `have_delegation`, and v4-specific delegation behavior.

## Integration Points
`nfs_dir_operations` and dentry operation tables plug this code into the VFS. Readdir interacts with the page cache via `nfs_dir_aops`, with lookup caching through `nfs_prime_dcache()`, and with stats/tracing through `nfs_inc_stats()` and `trace_nfs_*`. Atomic open integrates with NFSv4 OPEN and the regular file open context. Directory changes coordinate with `unlink.c` style silly rename helpers, async RPC task completion, fscache open setup, NFS inode cache invalidation, and pNFS/direct file layers through shared open and lock contexts.

## Risks
Cookie handling is fragile because servers may return non-monotonic or stale cookies, and 32-bit userspace may require position indexes instead of raw cookies. The folio cache stores separately allocated entry names, so every invalidation/free path must call `nfs_readdir_clear_array()`. Dentry verifier bit packing relies on change attributes being incremented by two. The unlink/rename block marker in `d_fsdata` must not race with lookup/open. Permission cache ordering uses RCU, spinlocks, rbtrees, LRUs, and memory barriers; mistakes can produce stale access grants or use-after-free bugs. Case-insensitive server support forces more conservative negative-dentry and alias pruning behavior.

## Test and Build Signals
Build coverage comes from compiling NFS client support with NFSv4 enabled and disabled, including directory, dentry, and access-cache paths. Runtime signals include `ls`, `find`, `stat`, create/remove/rename/link/symlink workloads on NFS mounts, READDIRPLUS cache-hit/miss tracing, negative lookup behavior, busy unlink silly-rename tests, case-insensitive server tests, and permission checks across changing credentials/groups. Lockdep/RCU/debug slab would be useful for dentry blocking, access cache reclamation, and folio name lifetime issues.
