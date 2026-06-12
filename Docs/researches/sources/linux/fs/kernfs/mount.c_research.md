# Research: sources/linux/fs/kernfs/mount.c

## Purpose
This file implements kernfs superblock setup, mount lookup/reuse, exportfs file handles, superblock teardown, root-to-superblock bookkeeping, and initialization of kernfs slab caches and global open-file locks.

## Important APIs/Data Structures
Shared APIs include `kernfs_sops`, `kernfs_root_from_sb()`, `kernfs_node_dentry()`, `kernfs_super_ns()`, `kernfs_get_tree()`, `kernfs_free_fs_context()`, `kernfs_kill_sb()`, and `kernfs_init()`. Global objects are `kernfs_node_cache`, `kernfs_iattrs_cache`, and `kernfs_locks`. `struct kernfs_super_info` ties a superblock to a `kernfs_root` and namespace tag.

## Control Flow
`kernfs_get_tree()` allocates a `kernfs_super_info`, uses `sget_fc()` with root/ns matching to reuse or allocate a superblock, fills new superblocks with `kernfs_fill_super()`, marks them active, assigns a UUID, and links them into `root->supers`. `kernfs_fill_super()` installs kernfs super operations, xattr handlers, optional export operations, root inode, root dentry, and default dentry operations. `kernfs_kill_sb()` removes the superblock from the root list before killing the anonymous superblock and freeing its info.

## Dependencies
The code depends on VFS mount and fs_context APIs, anonymous superblocks, dcache lookup helpers, exportfs, UUID/statfs helpers, kernfs inode and dentry operations, and root-level semaphores from `kernfs_root`.

## Integration Points
sysfs, cgroupfs, and other kernfs users call `kernfs_get_tree()` from their filesystem context operations after setting root, namespace, flags, and magic. `file.c` notification walks `kernfs_root->supers` populated here. Export users rely on `kernfs_encode_fh()`, `kernfs_fh_to_dentry()`, and `kernfs_get_parent_dentry()` when `KERNFS_ROOT_SUPPORT_EXPORTOP` is set.

## Risks
Superblock identity is root plus namespace tag; incorrect context setup can accidentally share or split mounts. `kernfs_node_dentry()` requires `KERNFS_ROOT_INVARIANT_PARENT` and uses name lookups while walking ancestors, so it is not safe for roots with mutable parentage. Freeze/thaw operations are deliberately disabled to avoid sysfs suspend/hibernate deadlocks. Export file-handle decoding can return `-ESTALE` when node IDs no longer exist.

## Test/Build Signals
Build coverage requires kernfs, fs_context, exportfs, and UUID helpers. Runtime signals include mount reuse for identical root/ns, separate superblocks for distinct namespaces, valid statfs fsids, successful root dentry creation, clean unmount removal from `root->supers`, and working exportfs lookup when enabled.
