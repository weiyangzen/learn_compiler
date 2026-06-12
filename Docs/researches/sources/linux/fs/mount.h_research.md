# Research: sources/linux/fs/mount.h

## Purpose

This private VFS header defines mount namespace and internal mount structures plus helper routines used by mount, namespace, and path-walk code. It bridges public `struct vfsmount` objects to the richer internal `struct mount` representation.

## Important APIs and Data Structures

- `struct mnt_namespace` tracks namespace identity, root mount, mount rbtree, user namespace, poll waitqueue, event counter, fsnotify marks, mount counts, and anonymous namespace state.
- `struct mount` embeds `struct vfsmount` and records parent/child topology, namespace membership, superblock mount list links, propagation state, mountpoint references, ids, pins, expiry state, fsnotify state, and overmount relationships.
- `struct mountpoint` stores a dentry and lists of mounts attached at that dentry.
- `struct mnt_pcp` stores per-cpu mount reference and writer counts for SMP builds.
- `real_mount()` converts `struct vfsmount *` to internal `struct mount *`.
- `mnt_has_parent()`, `is_mounted()`, `is_local_mountpoint()`, `anon_ns_root()`, `mnt_ns_attached()`, and `mnt_ns_empty()` are small topology/state helpers.
- `move_from_ns()` removes a mount from a namespace rbtree and updates cached first/last nodes.
- `mount_writer` and `mount_locked_reader` lock guards wrap `mount_lock` seqlock operations.

## Control Flow

The header provides inline helpers rather than standalone runtime flows. Path traversal code converts public mounts with `real_mount()`, checks parentage with `mnt_has_parent()`, and uses `__lookup_mnt()` to discover covering mounts. Namespace mutation code uses `move_from_ns()` to erase a mount's rb-node while maintaining namespace boundary pointers. Fsnotify helpers queue notification only when current or previous namespaces have mount marks.

Write-hold state is encoded in the low bit of `mnt_pprev_for_sb`, with helpers `test_write_hold()`, `set_write_hold()`, and `clear_write_hold()` masking that tagged pointer.

## Dependencies

The header includes public mount, seq-file, poll, namespace, and fs-pin declarations. It declares external objects and functions implemented elsewhere, including `nullfs_fs_type`, `notify_list`, `__lookup_mnt()`, `__legitimize_mnt()`, `__detach_mounts()`, `mount_lock`, `mounts_op`, `__is_local_mountpoint()`, `has_locked_children()`, `get_sequential_mnt_ns()`, and `mnt_ns_from_dentry()`.

## Integration Points

- `fs/namei.c` includes this header for mount crossing, path legitimacy, `follow_up()`, `follow_down()`, and mountpoint checks during removal/rename.
- Mount namespace implementation files own creation, mutation, propagation, and teardown of these structures.
- Procfs mount listing uses `struct proc_mounts` and `mounts_op`.
- Fsnotify integration uses namespace and mount mark connectors under `CONFIG_FSNOTIFY`.

## Risks

- `struct mount` contains several topology lists and tagged pointers; incorrect locking or pointer masking can corrupt namespace state.
- `move_from_ns()` requires the mount to be attached and namespace rbtree metadata to be accurate.
- `is_mounted()` treats NULL and ERR namespace pointers specially, so internal mounts must use the same sentinels consistently.
- Lock guard use must match `mount_lock` seqlock expectations; path-walk code relies on sequence validation for RCU correctness.
- Conditional fields under `CONFIG_SMP` and `CONFIG_FSNOTIFY` change structure layout.

## Test and Build Signals

- Build coverage is broad because many VFS files include this header; type or layout mistakes should fail quickly.
- Runtime signals include correct mount traversal, bind mount parent climbing, mount namespace listing, fsnotify mount events, and unmount/detach behavior.
- RCU/path-walk stress tests involving mount moves, overmounts, and namespace teardown are important because helpers in this header participate in sequence validation.
