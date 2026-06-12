# Research: sources/linux/fs/orangefs/namei.c

## Purpose
This file implements OrangeFS directory inode operations for namespace changes: create, lookup, unlink/rmdir, symlink, mkdir, and rename. It translates VFS name operations into OrangeFS upcalls and instantiates or updates VFS dentries and inodes.

## Important APIs and Data Structures
The exported operation table is `orangefs_dir_inode_operations`. Important functions are `orangefs_create()`, `orangefs_lookup()`, `orangefs_unlink()`, `orangefs_symlink()`, `orangefs_mkdir()`, and `orangefs_rename()`. It uses `struct orangefs_inode_s` parent references, `struct orangefs_kernel_op_s`, `struct orangefs_object_kref`, `struct iattr`, `fill_default_sys_attrs()`, `orangefs_new_inode()`, and `orangefs_iget()`.

## Control Flow
Create, symlink, and mkdir allocate an operation, fill parent reference, default attributes, and names, call `service_operation()`, receive a new object reference, allocate a new inode with the appropriate mode, instantiate the dentry, set its timeout, and update parent mtime/ctime. Lookup validates name length, sends a no-follow lookup, returns an inode through `orangefs_iget()` on success, a negative dentry on `-ENOENT`, or an error. Unlink and rmdir send `ORANGEFS_VFS_OP_REMOVE`, drop the target link count on success, and update parent times. Rename rejects nonzero flags, updates the target parent timestamp, sends old/new parent refs and names, and updates replaced inode ctime if present.

## Dependencies
The file depends on OrangeFS protocol upcall/downcall definitions, operation allocation/service, inode creation/lookup helpers from `inode.c`, ACL and setattr hooks from shared inode operations, and VFS dentry instantiation/splice semantics.

## Integration Points
`orangefs_dir_inode_operations` is attached to directory inodes by `orangefs_init_iops()` in `inode.c`. Dcache timeout state is shared with `dcache.c`. Server-side namespace mutations are executed by the daemon through the request-device path.

## Risks
The implementation does not support rename flags, so newer VFS rename modes return `-EINVAL`. Directory link counts are intentionally not maintained beyond a constant behavior, which can surprise tests expecting local POSIX nlink updates. Parent timestamps are updated locally through `__orangefs_setattr()` and must stay consistent with server metadata. Name copying uses fixed OrangeFS name limits and must reject oversized names before upcall submission.

## Test and Build Signals
Build requires VFS inode operation prototypes and OrangeFS service helpers. Runtime tests should cover create/open exclusivity interactions, lookup positive and negative dentries, symlink target size, mkdir/rmdir, unlink link-count changes, rename within and across directories, unsupported rename flags, parent timestamp updates, and daemon/server error propagation.
