# Research: sources/linux/fs/kernfs/kernfs-internal.h

## Purpose
This header defines kernfs-private data structures, locking predicates, helper accessors, and cross-file prototypes shared by the kernfs implementation. It is not a public kernfs API; it coordinates internals across mount, inode, directory, file, and symlink code.

## Important APIs/Data Structures
Important structures are `struct kernfs_iattrs`, `struct kernfs_root`, and `struct kernfs_super_info`. `kernfs_root` owns the root node, IDR state, syscall operations, mounted-superblock list, deactivation wait queue, tree/iattr/superblock semaphores, rename lock, and RCU teardown. Helper APIs include `kernfs_root()`, `kernfs_rcu_name()`, `kernfs_parent()`, `kernfs_dentry_node()`, directory revision helpers, and declarations for file, inode, dir, mount, and symlink operations.

## Control Flow
The header encodes the expected locking model. `kernfs_root()` uses RCU to find a node's root through its parent when present. `kernfs_rcu_name()` and `kernfs_parent()` permit dereference under RCU, `kernfs_rwsem`, `kernfs_rename_lock`, or final-reference conditions. Directory revision helpers update or compare `dentry->d_time` against `parent->dir.rev` for dcache coherency.

## Dependencies
It depends on lockdep, VFS, mutex/rwsem, xattr, public `<linux/kernfs.h>`, and fs-context definitions. It also names globals allocated in `mount.c`, such as `kernfs_node_cache`, `kernfs_iattrs_cache`, and `kernfs_locks`.

## Integration Points
Every listed kernfs implementation file includes this header. `inode.c` consumes `kernfs_iattrs`; `mount.c` consumes `kernfs_super_info`; `file.c` consumes `kernfs_locks` and exported file operation declarations; `symlink.c` uses parent/name helpers; directory code uses the declared active-reference and node-addition helpers.

## Risks
Misusing the parent/name accessors outside their locking rules can race with rename or reparent operations. `kernfs_root()` assumes parent nodes are directories and relies on RCU visibility. The `KN_DEACTIVATED_BIAS` active-reference convention is shared state; changing it requires auditing all active-reference arithmetic in dir/file code.

## Test/Build Signals
Build coverage is broad because most kernfs C files include this header. Signals include lockdep-clean kernfs rename/lookup/remove paths, RCU-safe parent/name access under stress, correct dentry invalidation on directory revision changes, and no type mismatches in the cross-file prototypes.
