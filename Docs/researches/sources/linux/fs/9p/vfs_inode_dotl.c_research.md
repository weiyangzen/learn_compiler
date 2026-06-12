# Research: sources/linux/fs/9p/vfs_inode_dotl.c

## Purpose
Implements 9P2000.L-specific inode and directory operations with richer POSIX-like protocol calls.

## Important APIs/data structures
Key APIs include `v9fs_open_to_dotl_flags`, `v9fs_inode_from_fid_dotl`, `v9fs_get_fsgid_for_create`, `v9fs_vfs_create_dotl`, `v9fs_vfs_atomic_open_dotl`, `v9fs_vfs_mkdir_dotl`, `v9fs_vfs_mknod_dotl`, `v9fs_vfs_symlink_dotl`, `v9fs_vfs_link_dotl`, `v9fs_vfs_rename_dotl`, `v9fs_vfs_unlinkat`, `v9fs_vfs_getattr_dotl`, `v9fs_vfs_setattr_dotl`, and dotl operation tables. It uses `struct p9_stat_dotl`, dotl open flag maps, qids, ACLs, and gid selection.

## Control flow
Inode creation fetches dotl getattr data, performs qid/generation matching through `iget5_locked`, initializes inode state, netfs, cache, and ACLs. Create/atomic_open clone parent fids, derive mode from ACLs, issue dotl create/open calls, instantiate dentries, and attach open fids. Directory and mutation operations use dotl protocol calls and invalidate affected parent/child metadata.

## Dependencies
Depends on p9 dotl client calls, VFS atomic open and inode-operation APIs, ACL helpers, fid management, cache helpers, and stat conversion helpers shared with `vfs_inode.c`.

## Integration points
Selected whenever the session protocol is 9P2000.L; integrates with `vfs_file.c` for open file operation handling and `vfs_super.c` for dotl super operations/statfs.

## Risks
Dotl tries to preserve POSIX semantics, so flag mapping, gid inheritance, ACL application, generation/qid matching, and unlink/rename invalidation are critical. Error unwinding must drop cloned fids and ACL references exactly once.

## Test/build signals
Runtime signals include dotl atomic open/create, mknod, symlink, link, rename, statfs/getattr/setattr, ACL inheritance, and cache behavior against a 9P2000.L server.
