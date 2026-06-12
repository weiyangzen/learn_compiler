# Research: sources/linux/fs/9p/vfs_super.c

## Purpose
Implements 9P superblock, mount, fs_context, statfs, and unmount handling.

## Important APIs/data structures
Important APIs/data are `v9fs_fill_super`, `v9fs_get_tree`, `v9fs_kill_super`, `v9fs_umount_begin`, `v9fs_statfs`, `v9fs_drop_inode`, `v9fs_write_inode`, `v9fs_init_fs_context`, `v9fs_context_ops`, `v9fs_super_ops`, `v9fs_super_ops_dotl`, and `v9fs_fs_type`.

## Control flow
Mount allocates session state, initializes the 9P session to obtain a root fid, allocates an anonymous superblock, fills block sizes, magic, xattr/super ops, BDI readahead settings, POSIX ACL flag, and dentry ops based on cache mode. It instantiates the root inode from the fid, loads ACLs, attaches the fid to the root dentry, and returns the root. Unmount cancels and closes the session after killing the anonymous superblock.

## Dependencies
Depends on VFS fs_context/superblock APIs, p9 client statfs, 9P session initialization/close, fid management, ACL/xattr code, and netfs writeback helpers.

## Integration points
Registered as the `9p` filesystem type by module initialization in `v9fs.c`; all VFS operation files depend on the session and superblock state established here.

## Risks
Mount failure unwinding must not leak root fids or session allocations. Cache mode controls dentry caching and inode drop policy. Dotl versus legacy super ops change statfs and xattr availability.

## Test/build signals
Runtime signals are successful 9P mount/unmount, root fid ownership transfer, statfs fallback behavior, visible mount options, and clean cancellation on forced unmount.
