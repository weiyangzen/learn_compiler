# Research: sources/linux/fs/9p/fid.c

## Purpose
Manages 9P fids attached to dentries and inodes, including lookup, walking, attach, and cleanup.

## Important APIs/data structures
Important APIs include `v9fs_fid_add`, `v9fs_open_fid_add`, `v9fs_fid_find_inode`, `v9fs_fid_lookup`, `v9fs_fid_lookup_with_uid`, `v9fs_fid_clone`, and fid cleanup helpers. It stores fids in `dentry->d_fsdata` and `inode->i_private` hlist chains.

## Control flow
Lookup first searches dentry fids for the requested uid, falls back to open inode fids, then walks from a parent fid or root fid. If no root fid exists and access mode allows it, it attaches a new fid to the server. Path walks are protected by the session `rename_sem` because path component names are taken from dentries. Add paths insert fids under dentry or inode locks and NULL the caller pointer to transfer ownership.

## Dependencies
Depends on net/9p client operations `p9_client_attach`, `p9_client_walk`, fid refcounting, VFS dentry/inode locking, and session access/protocol flags.

## Integration points
All 9P VFS operations use this layer to obtain the server-side object handle needed for reads, writes, xattrs, stat, create, and directory operations.

## Risks
Fid lifetime and locking are delicate: missing `p9_fid_put`, path walks racing rename, or uid/access mismatches can leak fids or use wrong credentials. Root attach behavior differs for `V9FS_ACCESS_SINGLE` versus multi-user modes.

## Test/build signals
Build signal is inclusion in every 9P build. Runtime signals include correct fid reuse, attach-on-demand, path walk success across nested dentries, and clean fid release in dentry/file teardown.
