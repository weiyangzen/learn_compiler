# Research: sources/linux/fs/afs/dir_silly.c

## Purpose
`dir_silly.c` implements AFS silly-rename behavior for open files that are unlinked or replaced while still referenced. Because AFS servers are stateless and do not know client open counts, the client hides a busy file under a temporary `.__afsXXXX` name and removes it when the final dentry/inode reference is released.

## Important APIs and data structures
- `afs_sillyrename()` chooses a hidden name, performs the server rename, marks `AFS_VNODE_SILLY_DELETED`, and moves the dentry.
- `afs_silly_iput()` runs during dentry iput and performs final server unlink.
- `afs_silly_rename_operation` and `afs_silly_unlink_operation` define RPC issue/success/edit callbacks.
- `dvnode->silly_key` stores the key used later for final cleanup.
- `DCACHE_NFSFS_RENAMED` identifies dentries that need silly-delete handling.

## Control flow
Silly rename rejects a dentry that was already renamed, generates hidden names until a negative dentry is found, holds the vnode inode, and performs `FS.Rename` through `afs_do_silly_rename()`. On success it marks the vnode silly-deleted and moves the original dentry to the hidden dentry. On interrupted/unknown results it drops both dentries to force later lookup.

On final iput, `afs_silly_iput()` serializes against rmdir, uses `d_alloc_parallel()` to handle lookup races, transfers the renamed flag to an alias if needed, marks lock state deleted to suppress lock-release complaints, and calls `afs_do_silly_unlink()`. The unlink path may fetch victim status after a directory conflict.

## Dependencies
This file depends on `internal.h` plus VFS dentry, name lookup, and fsnotify infrastructure. It calls directory edit helpers, `afs_alloc_operation()`, `afs_do_sync_operation()`, `afs_begin_vnode_operation()`, `afs_wait_for_operation()`, `afs_put_operation()`, fileserver remove/rename stubs, and YFS equivalents.

## Integration points
`dir.c` invokes `afs_sillyrename()` from unlink and target-replacing rename paths when dentries are busy. `afs_fs_dentry_operations.d_iput` routes `DCACHE_NFSFS_RENAMED` dentries into `afs_silly_iput()`. Locking integration marks `AFS_VNODE_LOCK_DELETED` before the final remove.

## Risks
Temporary name generation can collide and returns `-EBUSY` rather than deleting a possibly live file. Interrupted rename has unknown server state and forces dentries out of cache. Cleanup depends on preserving the original key in `dvnode->silly_key`; wrong key lifetime would break final unlink. Alias races are explicitly handled, but this path remains sensitive to dcache state and rmdir serialization.

## Test/build signals
Build should resolve silly hooks from `dir.c` and lock trace symbols from `flock.c`. Runtime signals include unlink of an open file leaving a hidden `.__afs` object, final close removing that object, dentry flags set/cleared through `DCACHE_NFSFS_RENAMED`, directory edit traces for silly add/remove, and correct behavior if the rename is interrupted.
