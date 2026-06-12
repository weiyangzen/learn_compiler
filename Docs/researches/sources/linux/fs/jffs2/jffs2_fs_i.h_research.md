# Research: sources/linux/fs/jffs2/jffs2_fs_i.h

## Purpose
Defines the per-inode private JFFS2 state embedded in Linux `struct inode`.

## Important APIs/data structures
- `struct jffs2_inode_info` is the core per-inode object.
- `sem` serializes JFFS2-specific inode state independently of VFS `i_rwsem`.
- `highest_version` tracks raw node version allocation for the inode.
- `fragtree` maps logical file ranges to full dnodes.
- `metadata` stores a metadata-only dnode or the only dnode for symlinks/device nodes.
- `dents` stores directory entries for directory inodes.
- `target` caches symlink target text.
- `inocache` points to always-resident inode cache state.
- `flags`, `usercompr`, and embedded `vfs_inode` connect JFFS2 state to VFS.

## Control flow
This header has no runtime flow. Its lock comment documents why JFFS2 uses `sem` instead of relying solely on VFS inode locking: GC needs to coordinate with inode state without deadlocking on `i_rwsem`.

## Dependencies
- Includes Linux rbtree, POSIX ACL, and mutex headers.
- Refers to JFFS2 dnode, dirent, and inode cache structs declared in nodelist-related headers.

## Integration points
- Accessed through `JFFS2_INODE_INFO()` style wrappers in OS-specific headers.
- Used by file, directory, fs, readinode, write, nodelist, GC, and debug code.
- The embedded `vfs_inode` allows conversion between Linux inode and JFFS2 private state.

## Risks
- `fragtree`, `metadata`, and `dents` lifetimes must stay synchronized with raw node obsolete marking and inode eviction.
- Locking discipline around `sem` is central; GC, read, write, and namespace paths rely on it.
- `metadata` has different meanings for directories, symlinks, device nodes, and ordinary metadata updates, which can cause misuse.

## Test/build signals
- Build failures usually indicate API drift in VFS embedding, ACL headers, or forward declarations.
- Runtime stress of concurrent read/write/GC/evict paths validates lock and lifetime assumptions.
- Symlink, device node, directory, and regular-file tests each exercise different fields.
