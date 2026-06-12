# Research: sources/linux/fs/afs/inode.c

## Purpose
`inode.c` creates, initializes, updates, attributes, and evicts AFS vnodes/inodes. It converts fileserver status and callback records into Linux inode state, manages cache cookies, handles root and lookup inode creation, and implements setattr.

## Important APIs and data structures
- `afs_iget()` creates or finds an inode for a returned FID/status.
- `afs_root_iget()` creates the volume root inode and fetches its status.
- `afs_fetch_status()` issues status refresh RPCs.
- `afs_vnode_commit_status()` atomically applies status/error/callback information under `vnode->cb_lock`.
- `afs_getattr()`, `afs_setattr()`, `afs_drop_inode()`, and `afs_evict_inode()` implement inode lifecycle and VFS attributes.
- `afs_fetch_status_operation` and `afs_setattr_operation` bind inode operations to RPC stubs.

## Control flow
New inode creation uses `iget5_locked()` with FID comparators and setters. For new inodes, `afs_inode_init_from_status()` sets ownership, timestamps, mode, nlink, operation tables, mapping operations, netfs context, data version, size, callback promise, and type-specific flags. Existing inodes are returned directly and later updated by committed status.

Status commit takes the callback seqlock, handles inline VNOVNODE errors by marking deleted, ignores speculative bulk status that races with local modification, applies normal status fields, updates callback promises, or drops nlink for unlinked operations without returned status. Data-version mismatches invalidate directories or mark file data for zapping. Setattr validates supported attributes and sizes, serializes with `validate_lock`, may locally shrink unwritten dirty data, otherwise sends store status/data and then adjusts pagecache/netfs/fscache state.

## Dependencies
This file depends on `internal.h`, `afs_fs.h`, VFS inode/stat/setattr APIs, netfs, fscache, callback/permit helpers, directory/file/symlink/mountpoint operation tables, and fileserver status/setattr stubs in `fsclient.c`.

## Integration points
`dir.c` calls `afs_iget()` after lookup/create status results and calls `afs_vnode_commit_status()` in mutation success callbacks. `file.c` depends on `afs_req_ops` being installed by `afs_set_netfs_context()`. Superblock setup uses `afs_root_iget()`. Dentry getattr/setattr hooks route here through inode operation tables assigned during inode initialization.

## Risks
AFS and YFS can return unexpected file types, stale vnode errors, or data-version jumps; these paths must avoid corrupting inode state. Speculative bulk status must not regress metadata during concurrent local modification. Directory size reported to userspace intentionally uses remote size, not the locally edited cache size. Eviction must flush dirty directories/symlinks before freeing folio queues and cache cookies. `iget5` uses low vnode bits as inode number even though YFS can support wider vnode IDs.

## Test/build signals
Build signals include operation table references for files, directories, symlinks, and mountpoints. Runtime signals include root mount fetching vnode 1 status, lookup returning correctly typed inodes, callback promise changes reflected in validation, stat after silly-delete showing reduced nlink, truncate/setattr updating pagecache and fscache size, and eviction releasing directory buffers, symlink bodies, permits, silly keys, lock keys, and writeback keys.
