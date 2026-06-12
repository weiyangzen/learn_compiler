# Research: sources/linux/fs/9p/vfs_inode.c

## Purpose
Implements legacy and dotu 9P inode operations, inode allocation/free, stat conversion, lookup, create, mkdir, symlink, link, unlink, rename, getattr/setattr, and inode refresh.

## Important APIs/data structures
Important APIs include `v9fs_uflags2omode`, `v9fs_blank_wstat`, `v9fs_alloc_inode`, `v9fs_free_inode`, `v9fs_set_netfs_context`, `v9fs_init_inode`, `v9fs_evict_inode`, `v9fs_inode_from_fid`, `v9fs_get_inode`, `v9fs_vfs_lookup`, `v9fs_refresh_inode`, `v9fs_vfs_setattr`, and operation tables for dirs/files/symlinks. It uses `struct p9_wstat`, `struct object_info` equivalents in p9 stats, and `struct v9fs_inode` qids.

## Control flow
Mode conversion maps Unix permissions and special types to Plan 9 mode bits and back. Inode creation initializes VFS operation tables by file type and protocol, assigns netfs context, gets cache cookies, and loads ACL state. VFS operations obtain parent or target fids, issue p9 create/remove/wstat/walk/stat calls, instantiate or invalidate dentries/inodes, and refresh attributes when cache-validity flags demand it.

## Dependencies
Depends on p9 legacy/dotu protocol client calls, VFS inode/dentry APIs, fid lookup, cache setup, ACL/xattr hooks, and netfs inode embedding.

## Integration points
This file supplies the non-9P2000.L operation tables used by `vfs_super.c` mount setup and by inode construction. It shares helper APIs with dotl code and address/file/dentry layers.

## Risks
Protocol differences are a major risk: special files and symlinks require dotu or dotl support, while legacy mode has reduced semantics. Attribute refresh and inode aliasing must compare qids carefully. Create/remove/rename must invalidate parent metadata to avoid stale cache.

## Test/build signals
Runtime signals include legacy/dotu create/lookup/remove/rename/setattr behavior, correct mode/type translation, inode eviction cache cleanup, and ACL/cache initialization during inode instantiation.
