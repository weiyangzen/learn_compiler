# Research: sources/linux/include/linux/nfs_fs.h

## Purpose
Declares core Linux NFS client filesystem structures, inode state, open/lock contexts, cache-validity flags, helper inlines, and exported client filesystem operations.

## Important APIs/Data Structures
`nfs_access_entry` caches access checks per credential/group. `nfs_lock_context`, `nfs_open_context`, and `nfs_open_dir_context` track open, lock, credential, and directory read state. `nfs_inode` extends VFS inode state with file handles, cache validity, attribute timeouts, access cache, directory/file-specific state, NFSv4 delegation/layout data, I/O counters, and optional netfs context. Inline helpers include `NFS_I`, `NFS_SB`, `NFS_FH`, `NFS_SERVER`, `NFS_CLIENT`, `NFS_PROTO`, attr timeout selection, stale/fileid helpers, revalidation marking, and file-open credential accessors. Many externs declare inode, directory, file, direct I/O, writeback, commit, sysctl, namespace, and unlink operations.

## Control Flow
NFS VFS operations use these structures to look up or instantiate inodes, validate cached attributes/access, manage opens and locks, perform read/write/writeback/commit, and invalidate data when server change attributes indicate inconsistency.

## Dependencies
Depends on UAPI NFS fs definitions, memory management/page cache, rbtrees, refcounts, semaphores, SUNRPC auth/client types, NFS protocol/XDR/server headers, and optional netfs/fscache.

## Integration Points
Central integration point between VFS, SUNRPC, NFSv2/v3/v4 protocol ops, netfs/fscache, localio, pNFS, ACL/security label, sysctl, automount/referral, and writeback subsystems.

## Risks
Cache-validity flags drive correctness of client-side caching; missing invalidation can expose stale data. Open/lock context lifetimes are RCU/refcounted. Out-of-order change tracking has bounded gap storage. Union layout differs with `CONFIG_NFS_FSCACHE`.

## Test/Build Signals
Build across NFS version and fscache configs. Tests should cover inode revalidation, access cache hits/misses, open/close/lock lifecycle, directory cookies, mmap writes, writeback/commit, silly rename/unlink races, and pNFS/delegation invalidation.
