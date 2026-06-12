# Research: sources/linux/fs/kernfs/inode.c

## Purpose
This file maps persistent `kernfs_node` metadata into VFS inodes. It handles inode allocation and eviction, permissions, getattr/setattr, timestamp/ownership persistence, and xattr storage for kernfs-backed virtual filesystems.

## Important APIs/Data Structures
The central data structure is `struct kernfs_iattrs`, allocated lazily from `kernfs_iattrs_cache` and containing uid, gid, atime, mtime, ctime, a `simple_xattrs` pointer, and user xattr limits. Public/shared functions include `kernfs_setattr()`, `kernfs_iop_setattr()`, `kernfs_iop_getattr()`, `kernfs_iop_permission()`, `kernfs_iop_listxattr()`, `kernfs_get_inode()`, `kernfs_evict_inode()`, `kernfs_xattr_get()`, and `kernfs_xattr_set()`.

## Control Flow
`kernfs_get_inode()` performs `iget_locked()` using `kernfs_ino()` and initializes new inodes with `kernfs_init_inode()`. Initialization pins the node, sets mapping operations to `ram_aops`, refreshes attributes, and chooses directory, file, or symlink inode/file operations by kernfs type. Attribute updates take `kernfs_iattr_rwsem`, validate with `setattr_prepare()`, update `kernfs_iattrs`, then mirror supported fields into the inode. getattr and permission refresh inode fields from the persistent node copy before calling generic VFS helpers.

## Dependencies
The file depends on `kernfs-internal.h`, VFS inode and permission helpers, `ram_aops` and `simple_inode_init_ts()` from libfs, simple xattr helpers, security/user/trusted xattr namespaces, and the kernfs root iattr semaphore.

## Integration Points
`mount.c` calls `kernfs_get_inode()` when building root dentries and exportfs aliases. `dir.c`, `file.c`, and `symlink.c` provide the type-specific operations installed by `kernfs_init_inode()`. `kernfs_xattr_handlers` is attached to superblocks during `kernfs_fill_super()`, making the get/set handlers visible to the VFS.

## Risks
`kernfs_iattrs` allocation is lazy and uses `try_cmpxchg()`, so callers must handle `-ENOMEM` and races. Size changes are ignored by `kernfs_iop_setattr()`, which is intentional for virtual files but can surprise generic setattr assumptions. User xattrs are only supported when `KERNFS_ROOT_SUPPORT_USER_XATTR` is set; otherwise user xattr set returns `-EOPNOTSUPP`. Permission checks refuse RCU-walk via `-ECHILD`.

## Test/Build Signals
Build signals include successful compilation with xattr and security headers. Runtime checks include stable inode numbers/generations, correct directory link counts, persisted chmod/chown/timestamps across inode eviction, expected user/trusted/security xattr behavior, and clean node reference release from `kernfs_evict_inode()`.
