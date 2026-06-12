# Research: sources/linux/fs/jfs/jfs_inode.c

## Purpose

`jfs_inode.c` contains inode initialization helpers for JFS, including VFS flag projection and new inode allocation.

## Important APIs/data structures

- `jfs_set_inode_flags(struct inode *inode)` maps JFS-specific mode bits to Linux inode flags.
- `ialloc(struct inode *parent, umode_t mode)` allocates a new VFS inode and a backing JFS disk inode.
- It uses `struct jfs_inode_info`, `JFS_IP`, `JFS_SBI`, `diAlloc`, quota helpers, and inode initialization functions.

## Control flow

`jfs_set_inode_flags` reads `JFS_IP(inode)->mode2`, builds a Linux flag mask for immutable, append-only, noatime, dirsync, and sync semantics, then calls `inode_set_flags`.

`ialloc` calls `new_inode`, allocates a disk inode through `diAlloc`, inserts the inode into the inode hash with `insert_inode_locked`, initializes ownership, stores saved uid/gid for mount override behavior, initializes quota and charges the inode, inherits selected flags from the parent, assigns directory or regular/symlink mode bits, sets timestamps/generation, clears JFS-private fields, applies inode flags, and returns the initialized inode. Error paths drop quota state, clear link count, discard or put the inode as appropriate.

## Dependencies

The file depends on Linux inode/quota APIs, `jfs_incore.h` for private inode state, `jfs_filsys.h` for mode/feature constants, `jfs_imap.h` for `diAlloc`, `jfs_dinode.h` for JFS mode bits, and debug reporting.

## Integration points

- Called from JFS create/mkdir/symlink/mknod paths to instantiate new filesystem objects.
- `diAlloc` connects the VFS inode to an inode number, inode extent, imap inode, and allocation group.
- Quota initialization must happen after inode ownership is initialized and before the inode is exposed as successfully allocated.
- Inherited flags influence later write, append, sync, and directory behavior.

## Risks

- Error handling spans VFS inode lifetime, disk inode allocation, and quotas; incorrect cleanup can leak an allocated inode or quota charge.
- Parent flag inheritance must mask only valid inheritable JFS flags, especially for symlinks where immutable/append flags are removed.
- `insert_inode_locked` failure after disk inode allocation relies on later inode cleanup paths to unwind correctly.
- Saved uid/gid values matter when uid/gid mount options override visible ownership.

## Test/build signals

- Build signal: prototypes must match `jfs_inode.h`.
- Runtime signal: create files, directories, symlinks, special files, quota-limited creation, inherited immutable/append/noatime/sync flags, and failure injection around `new_inode`, `diAlloc`, hash insertion, and quota charging.
