# Research: sources/linux/fs/kernfs/symlink.c

## Purpose
This file implements kernfs symlink node creation and dynamic symlink target resolution. It creates `KERNFS_LINK` nodes and computes relative paths from a symlink's parent to the target node at lookup time.

## Important APIs/Data Structures
The main API is `kernfs_create_link()`, which returns a new link node or an `ERR_PTR()`. `kernfs_symlink_iops` provides VFS symlink operations, reusing kernfs xattr, setattr, getattr, and permission handlers. The link stores its target in `kn->symlink.target_kn` and owns a kernfs reference to that target.

## Control Flow
`kernfs_create_link()` derives ownership from the target's `iattr` if present, creates a `S_IFLNK|0777` node, propagates namespace tags when namespaces are enabled, stores and references the target, then calls `kernfs_add_one()`. `kernfs_iop_get_link()` allocates a page-sized buffer, calls `kernfs_getlink()`, and returns it via a delayed `kfree_link()` cleanup. `kernfs_get_target_path()` walks up from the symlink parent to a common base and then reverse-fills the target path components.

## Dependencies
The file depends on VFS symlink operations, GFP allocation, `kfree_link()` from libfs, kernfs parent/name helpers, namespace checks, and the root `kernfs_rwsem` to stabilize tree traversal while building a target path.

## Integration Points
`inode.c` installs `kernfs_symlink_iops` for `KERNFS_LINK` nodes. Directory creation/removal code owns node addition and eventual reference dropping. Consumers such as sysfs use `kernfs_create_link()` to expose links between virtual objects while preserving kernfs namespace semantics.

## Risks
Relative path construction can fail with `-ENAMETOOLONG` when many `../` or target components exceed `PATH_MAX`. A degenerate target path shorter than two bytes returns `-EINVAL`. The code relies on the target node reference held by the symlink and on `kernfs_rwsem` to keep parent/name relationships stable during path generation.

## Test/Build Signals
Build signals include successful linkage with kernfs inode/xattr helpers and libfs `kfree_link()`. Runtime checks include correct symlink ownership, namespace tag propagation, relative link text across sibling and ancestor paths, graceful `readlink()` allocation failures, and target references surviving until link removal.
