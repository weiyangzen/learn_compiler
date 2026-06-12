# Research: sources/linux/fs/nfs/inode.c

## Purpose
`inode.c` implements core NFS client inode lifecycle, attribute caching, open/lock context management, page-cache revalidation, fattr/fhandle allocation, inode cache allocation, NFS workqueue setup, per-network namespace registration, keyring setup, and module init/exit. It is the central bridge between VFS inode operations and NFS protocol-specific RPC operations.

## Important APIs/data structures
Major exported APIs include:

- Inode lifecycle/cache: `nfs_fhget()`, `nfs_ilookup()`, `nfs_clear_inode()`, `nfs_evict_inode()`, `nfs_alloc_inode()`, `nfs_free_inode()`.
- Cache invalidation/revalidation: `nfs_set_cache_invalid()`, `nfs_zap_caches()`, `nfs_zap_mapping()`, `nfs_revalidate_inode()`, `nfs_revalidate_mapping()`, `nfs_clear_invalid_mapping()`, `nfs_refresh_inode()`.
- Attribute mutation: `nfs_setattr()`, `nfs_setattr_update_inode()`, `nfs_post_op_update_inode()`, `nfs_post_op_update_inode_force_wcc()`.
- Metadata helpers: `nfs_fattr_init()`, `nfs_fattr_set_barrier()`, `nfs_alloc_fattr()`, `nfs_alloc_fattr_with_label()`, `nfs_alloc_fhandle()`, `nfs_compat_user_ino64()`.
- Open/lock contexts: `alloc_nfs_open_context()`, `get_nfs_open_context()`, `put_nfs_open_context()`, `nfs_get_lock_context()`, `nfs_put_lock_context()`, `nfs_open()`, `nfs_file_set_open_context()`, `nfs_file_clear_open_context()`.

Important internal structures include `struct nfs_inode`, `struct nfs_fattr`, `struct nfs_fh`, `struct nfs_open_context`, `struct nfs_lock_context`, `struct nfs_find_desc`, and the out-of-order change tracking stored in `nfsi->ooo`.

## Control flow
Inode acquisition uses `nfs_fhget()`, which normalizes mountpoint fileids, looks up or creates an inode by fileid/filehandle/type, initializes VFS operations based on file type, fills initial attributes from `struct nfs_fattr`, sets cache invalid bits for missing supported attributes, initializes fscache for regular files, and unlocks new inodes. Existing inodes are refreshed through `nfs_refresh_inode()`.

Attribute reads enter `nfs_getattr()`. It computes the requested statx mask, optionally flushes dirty regular-file data for ctime/mtime/change-cookie queries, checks attribute timeout and invalid bits, calls `__nfs_revalidate_inode()` when needed, then fills `struct kstat` from cached inode fields.

Revalidation calls protocol `getattr()` and then `nfs_refresh_inode()`. Refresh compares generation counters and change attributes to avoid applying stale RPC replies. Newer attributes call `nfs_update_inode()`, while uncertain attributes only mark invalid bits through `nfs_check_inode_attributes()`. `nfs_update_inode()` validates fileid/type, handles weak cache consistency data, preserves delegated attributes, updates timestamps/change/size/mode/owner/group/link/block fields, adjusts attribute timeout, and invalidates data/access/ACL/xattr caches when server-side changes are detected.

Mapping revalidation serializes data invalidation with `NFS_INO_INVALIDATING`, clears `NFS_INO_INVALID_DATA` before invalidating page cache, writes back regular files when needed, and wakes waiters after invalidation. Setattr flushes dirty data, handles delegated timestamp updates, calls protocol `setattr()`, truncates local cache if size changes, and refreshes inode attributes.

Open context flow allocates an `nfs_open_context`, attaches it to `file->private_data` and the inode open-file list, opens fscache use, and on close removes it, calls protocol `close_context()`, invalidates pages after fatal write errors, and releases credentials/dentries/local I/O handles.

Module initialization creates keyring/sysfs/proc/pernet state, workqueues, page/inode/direct caches, and registers NFS filesystems. Exit tears these resources down in reverse.

## Dependencies
This file depends on VFS inode/pagecache/statx APIs, SUNRPC clients and metrics, NFS protocol ops, NFSv4 delegation/layout/security-label support, fscache/netfs helpers, pNFS synchronization, NFS page/writeback caches, access/ACL caches, proc/sysfs/net namespace support, keyrings, workqueues, and local I/O helpers.

## Integration points
`inode.c` is used by mount root setup (`getroot.c` via `nfs_fhget()`), fscache (`fscache.c`/`fscache.h` via inode cookie initialization and open-file hooks), pNFS layout code through inode layoutcommit/revalidation interactions, and filesystem registration through `register_nfs_fs()`. Protocol-specific NFS modules supply `rpc_ops`, file/dir inode operations, getattr/setattr, and close-context behavior.

## Risks
The highest-risk area is cache coherency under concurrency: attribute RPC replies can race with local writes, writeback, delegation state, layoutcommit, and other attribute updates. Generation counters, change attributes, WCC data, and `nfsi->ooo` gap tracking must remain consistent. Page-cache invalidation intentionally clears invalid flags before invalidating to close races, so memory barriers and bit locks are critical. Open-context refcounting uses the embedded lock-context count; incorrect list/ref handling can leak contexts or free them while RCU readers run. Delegated attributes intentionally suppress some invalidations, making delegation checks security- and correctness-sensitive.

## Test/build signals
Build signals include compiling with combinations of NFSv4, NFSv4.2 security labels/xattrs, fscache, local I/O, compat, and keyring support. Runtime signals include successful inode creation for regular files, directories, symlinks, special files, referrals, and mountpoints; correct statx masks after invalidation; stable behavior under concurrent reads/writes/truncates; no stale inode reuse after fileid/type changes; correct close-to-open revalidation; and clean module init/exit with all caches/workqueues/pernet state released.
