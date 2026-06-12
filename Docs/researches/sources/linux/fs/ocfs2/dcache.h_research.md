# Research: sources/linux/fs/ocfs2/dcache.h

## Purpose
`dcache.h` declares OCFS2 dentry-cache interfaces and the shared dentry lock structure used by `dcache.c`, name lookup, rename, and DLM glue.

## Important APIs/Data Structures
- `struct ocfs2_dentry_lock` contains a local reference count, parent directory block number, pinned inode pointer, and `struct ocfs2_lock_res` used as the cluster dentry lock.
- `ocfs2_dentry_ops` is the VFS dentry operations table implemented in `dcache.c`.
- `ocfs2_dentry_attach_lock()` attaches a dentry to a cluster dentry lock for a specific inode and parent block.
- `ocfs2_dentry_lock_put()` releases a reference to a dentry lock and frees the lock resource when the count reaches zero.
- `ocfs2_find_local_alias()` finds a matching local dentry alias for a parent block number.
- `ocfs2_dentry_move()` updates dentry lock state during rename before moving the VFS dentry.
- `dentry_attach_lock` is the global spinlock protecting attach/detach reference updates.
- `ocfs2_dentry_attach_gen()` stores generation data on negative dentries.

## Control Flow
- Lookup code attaches either generation metadata for negative dentries or a dentry lock for positive dentries.
- Dentry finalization calls back into `ocfs2_dentry_lock_put()` through `ocfs2_dentry_ops`.
- Rename code uses `ocfs2_dentry_move()` to switch lock resources when parent directories change.

## Dependencies
- Requires VFS `struct dentry`, `struct inode`, and OCFS2 `struct ocfs2_lock_res`.
- The header assumes inclusion in OCFS2 code that has the relevant inode/superblock and locking declarations available.

## Integration Points
- Used by OCFS2 name lookup, unlink, rename, and DLM glue paths that manage distributed dentry invalidation.
- The embedded `ocfs2_lock_res` is initialized and dropped by DLM glue helpers, making this structure a bridge between VFS dentries and cluster locks.

## Risks
- The reference count is protected externally by `dentry_attach_lock`; users must not manipulate `dl_count` locklessly.
- `dl_inode` intentionally pins the inode until lock resource destruction, so leaks in dentry lock lifetime keep inodes referenced.
- Parent block number is part of lock identity; passing the wrong parent creates invalid sharing between directory entries.

## Test/Build Signals
- Compile coverage should catch mismatches between declared functions and `dcache.c`.
- Runtime validation should pair every attach with `.d_iput`/lock put and verify no leaked dentry lock resources after lookup/rename/unlink stress.
