# Research: sources/linux/fs/namespace.c

## Purpose

`namespace.c` is the core VFS mount namespace implementation. It owns mount allocation, reference counting, mountpoint lookup, mount tree attachment and detachment, namespace cloning, legacy and new mount-related syscalls, idmapped mount attribute changes, mount enumeration, and namespace proc integration. It is also responsible for initializing the initial mount namespace with the immutable `nullfs` base and mutable `rootfs` layer.

## Important APIs/Data Structures

- Global state includes `mount_hashtable`, `mountpoint_hashtable`, `mnt_id_xa`, `mnt_group_ida`, `namespace_sem`, `mount_lock`, the unmounted/mountpoint cleanup lists, and `init_mnt_ns`.
- `struct mount_kattr` is the internal normalized form of `struct mount_attr`, carrying set/clear mount flags, propagation, lookup flags, idmap/user namespace state, and recursive/idmap replacement flags.
- `struct pinned_mountpoint` keeps a mountpoint hash entry pinned while namespace operations hold the relevant inode and namespace locks.
- Exported mount lifetime and access APIs include `mntget()`, `mntput()`, `mnt_want_write()`, `mnt_drop_write()`, `mnt_want_write_file()`, `mnt_drop_write_file()`, `kern_mount()`, `kern_unmount()`, `kern_unmount_array()`, `clone_private_mount()`, and `mount_subtree()`.
- Syscall entry points implemented here include `mount`, `umount`, `open_tree`, `open_tree_attr`, `fsmount`, `move_mount`, `pivot_root`, `mount_setattr`, `statmount`, and `listmount`.
- `mounts_op`, `mntns_operations`, and the `mount-max` sysctl connect mount namespace state to procfs and sysctl consumers.

## Control Flow

Mount creation starts through `vfs_create_mount()`, `fc_mount()`, `vfs_kern_mount()`, or the syscall paths. `alloc_vfsmnt()` allocates IDs, device names, per-CPU counters, list nodes, and a default `nop_mnt_idmap`; `setup_mnt()` binds a root dentry and superblock. Attachment paths pin the destination with `do_lock_mount()` or `lock_mount_exact()`, then use `attach_recursive_mnt()` and `commit_tree()` to add the source tree into the namespace rbtree, hash table, parent child lists, and propagation graph.

Unmount flows enter through `path_umount()` or internal detach paths, validate capability and mount state, then call `do_umount()` and `umount_tree()`. The unmount logic handles expire marks, forced unmount callbacks, lazy detach, propagation, busy checks, namespace event updates, fsnotify notification queuing, RCU-delayed final `mntput()`, and mountpoint cleanup after `namespace_unlock()`.

Namespace cloning is handled by `copy_mnt_ns()`, `create_new_namespace()`, and `get_detached_copy()`. These clone or copy mount trees, lock mount attributes when crossing user namespaces, assign mounts to an rbtree ordered by unique mount ID, update fs root/pwd when needed, and register non-anonymous namespaces in the namespace tree. Anonymous namespaces are used for detached `open_tree()`/`fsmount()` results and are dissolved through `dissolve_on_fput()`.

The legacy `mount()` path copies user strings/options, converts old mount flags into VFS mount and superblock flags, and dispatches to remount, bind, propagation change, move, or new mount creation. The new mount API path uses fs contexts, O_PATH namespace files, `move_mount()`, `fsmount()`, and `open_tree()` to create or move detached mount trees.

`mount_setattr()` and `open_tree_attr()` parse `struct mount_attr`, validate locked flags, idmapped mount rules, propagation changes, recursive application, and active writers, then atomically commit flag/idmap/propagation changes under `mount_lock`. `statmount()` and `listmount()` use mount namespace IDs, unique mount IDs, reachability checks, and namespace read locking to expose structured mount metadata and mount ID lists to userspace.

## Dependencies

This file depends heavily on VFS core headers for dentries, paths, superblocks, fs contexts, user namespaces, namespace proc files, security hooks, ID mappings, syscalls, sysctl, fsnotify, task work, and uaccess helpers. It calls propagation helpers from `pnode.h`, internal VFS helpers from `internal.h`, namespace tree helpers from `linux/nstree.h`, and pidfs/nsfs dentry operations to avoid namespace loops. It also integrates with rootfs/nullfs initialization, sysfs/kernfs/shmem initialization, and filesystem-specific `super_operations` methods such as `show_options`, `show_devname`, and `umount_begin`.

## Integration Points

- VFS file operations use `mnt_want_write*()` and `mnt_drop_write*()` to serialize writes against readonly remounts and filesystem freeze state.
- Path lookup and automount code use `lookup_mnt()`, `finish_automount()`, `path_is_mountpoint()`, and `__detach_mounts()`.
- Process creation and namespace switching use `copy_mnt_ns()`, `put_mnt_ns()`, and `mntns_operations`.
- Userspace mount management enters through the syscall implementations and observes state through `/proc/*/mount*`, `statmount()`, `listmount()`, and proc namespace files.
- Filesystem and cache code can create long-term kernel mounts with `kern_mount()` and release them with `kern_unmount*()`.
- Security modules are consulted through mount, unmount, move, pivot-root, statfs, and option-display hooks.

## Risks

The file has high concurrency risk: `namespace_sem`, `mount_lock`, RCU, per-CPU reference counters, task work cleanup, and lock ordering must remain consistent or mount lookup, unmount, and namespace teardown can race. Writer hold barriers around readonly remounts are subtle and protect against writes slipping through during flag changes. Mount propagation, locked mounts, anonymous namespace ownership, and namespace-loop checks are security-sensitive. User-copy paths for legacy mount options and structured stat/list requests must preserve size, overflow, and access validation. IDmapped mount changes are intentionally restricted to anonymous or never-exposed mounts; relaxing these checks could expose wrong ownership semantics.

## Test/Build Signals

Compile coverage requires the core VFS build plus configurations for `CONFIG_PROC_FS`, `CONFIG_FSNOTIFY`, `CONFIG_SYSCTL`, SMP/non-SMP, and namespace support. Runtime signals include successful boot through `mnt_init()`/`init_mount_tree()`, `mount`/`umount`/`pivot_root`/`move_mount`/`mount_setattr` syscall behavior, proc mount listing, `statmount()`/`listmount()` ABI tests, mount namespace clone/unshare/setns tests, idmapped mount tests, propagation tests, readonly remount write-blocking tests, and lockdep/KASAN/RCU reports under mount churn.
