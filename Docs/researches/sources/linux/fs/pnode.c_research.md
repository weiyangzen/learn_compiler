# Research: sources/linux/fs/pnode.c

## Purpose
`pnode.c` implements mount propagation for shared, slave, private, and unbindable mounts. It manages peer groups, master/slave relationships, propagation of new mounts, propagation-aware unmount decisions, and mount flag changes that are required by namespace and mount operations.

## Important APIs/Data Structures
The main externally visible functions are `get_dominating_id()`, `change_mnt_propagation()`, `bulk_make_private()`, `propagate_mnt()`, `propagation_would_overmount()`, `propagate_mount_busy()`, `propagate_mount_unlock()`, and `propagate_umount()`. The key data structure is `struct mount`, especially its `mnt_share`, `mnt_slave`, `mnt_slave_list`, `mnt_master`, `mnt_group_id`, `mnt_mounts`, `mnt_parent`, `mnt_mountpoint`, `overmount`, and propagation flags in `mnt_t_flags`.

## Control Flow
Propagation traversal uses helpers such as `next_peer()`, `first_slave()`, `next_slave()`, `propagation_next()`, and `next_group()` to walk peer groups and slave subtrees. `change_mnt_propagation()` updates one mount's sharing state, detaches or transfers slave lists, and handles unbindable/private transitions. `propagate_mnt()` walks destination peer groups depth-first, calls `copy_tree()` for secondary mount copies, attaches them with `mnt_set_mountpoint()`, links them into `tree_list`, and checks namespace mount-count limits. Unmount propagation starts with `gather_candidates()`, trims candidates via `trim_one()` and `handle_locked()`, reparents surviving overmounts, then folds accepted propagated unmounts into the caller's set.

## Dependencies
The implementation depends on mount namespace internals from `mount.h` and `internal.h`, VFS mountpoint lookup (`__lookup_mnt()`), mount-copying (`copy_tree()`), reachability checks, namespace mount accounting, and mount locking rules. It expects callers to hold namespace and mount locks as documented in comments for operations such as propagation changes, busy checks, and unmount propagation.

## Integration Points
This file is used by mount namespace operations that attach, detach, clone, or reclassify mounts. `propagate_mnt()` integrates with tree attachment by returning copied secondaries in a hash/list for later commit. `propagate_umount()` integrates with `umount_tree()` by expanding the set of mounts to detach and by temporarily reparenting surviving overmounts so the caller can detach stacks consistently.

## Risks
The most fragile logic is graph traversal over peer/slave relationships. Peer groups are assumed to be contiguous in slave lists, and several functions rely on mark bits (`T_MARKED`, `T_UMOUNT_CANDIDATE`) being cleared on all exit paths. Incorrect propagation can leak mounts across namespaces, overmount the wrong target, fail to unmount propagated peers, or unlock `MNT_LOCKED` mounts too broadly. Error handling in `propagate_mnt()` must leave temporary marks cleaned even when copying or mount counting fails.

## Test/Build Signals
Build signals are ordinary VFS/mount namespace builds. Runtime signals include shared mount propagation tests, slave mount inheritance tests, recursive private/unbindable transitions, bind mount propagation under chroot-like roots, busy unmount behavior with propagated children, and mount namespace limit failures from `count_mounts()`.
