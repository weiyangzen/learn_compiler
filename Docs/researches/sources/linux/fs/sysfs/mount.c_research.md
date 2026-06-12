# Research: sources/linux/fs/sysfs/mount.c

## Purpose
`mount.c` initializes and mounts the sysfs filesystem using kernfs. It creates the global sysfs kernfs root, defines the `sysfs` filesystem type, and handles namespace-aware mount contexts.

## Important APIs/data structures
Important globals are `sysfs_root` and exported `sysfs_root_kn`. The filesystem type is `sysfs_fs_type`, with `.name = "sysfs"`, `.init_fs_context = sysfs_init_fs_context`, `.kill_sb = sysfs_kill_sb`, and `FS_USERNS_MOUNT`. The fs-context operations are `sysfs_fs_context_ops`, with `.free` and `.get_tree`.

## Control flow
`sysfs_init()` creates the kernfs root with `KERNFS_ROOT_EXTRA_OPEN_PERM_CHECK`, stores its root node in `sysfs_root_kn`, and registers `sysfs_fs_type`. On mount, `sysfs_init_fs_context()` checks network namespace mount permission for non-kernel mounts, allocates `struct kernfs_fs_context`, grabs the current network namespace tag, sets kernfs root and magic, adjusts `fc->user_ns` to the net namespace user namespace, marks the context global, and installs operations. `sysfs_get_tree()` delegates to `kernfs_get_tree()` and marks newly created superblocks user-namespace visible. Unmount calls `sysfs_kill_sb()`, which kills the kernfs superblock and drops the namespace tag.

## Dependencies
The file depends on kernfs mount support, kobject namespace helpers, network namespaces, user namespaces, VFS fs-context infrastructure, sysfs magic constants, and filesystem registration.

## Integration points
All sysfs directory and file helpers assume `sysfs_root_kn` has been initialized. User space mounts sysfs through this filesystem type. Namespace tagging integrates sysfs with per-network-namespace kobject views.

## Risks
Incorrect namespace reference handling can leak or prematurely drop namespace tags. Mount permission checks must prevent unauthorized non-kernel namespace mounts. Failure after root creation must destroy the kernfs root to avoid leaks.

## Test/build signals
Signals include boot-time `sysfs_init()` success, `/sys` mounting in init and network namespaces, proper `SB_I_USERNS_VISIBLE` flagging on new superblocks, and clean unmount with namespace references released.
