# Research: sources/linux/fs/smb/server/mgmt/share_config.h

## Purpose
`share_config.h` defines the in-kernel representation of a KSMBD share and the helper API for accessing share policy, mode masks, flags, and cached lookup results.

## Important APIs/Data Structures
`struct ksmbd_share_config` stores share name, path, path size, flags, veto list, resolved `struct path`, refcount, hash node, create/directory masks, forced mode bits, and forced uid/gid. Inline helpers compute effective file and directory modes, test share flags, and drop references through `ksmbd_share_config_put()`. Constants define invalid forced uid/gid values.

## Control Flow
Tree connect and VFS code obtain a referenced share through `ksmbd_share_config_get()`. They test flags and compute modes inline, then call `ksmbd_share_config_put()` when finished. The final put dispatches to the implementation cleanup path.

## Dependencies
It depends on Linux workqueue, hashtable, path, and Unicode definitions, plus `struct ksmbd_work` from the caller side. Flag values are supplied by `ksmbd_netlink.h` through implementation users.

## Integration Points
`tree_connect.c` stores a referenced share in each tree connection. VFS create/mkdir paths use mode helpers. Directory enumeration or create paths can call `ksmbd_share_veto_filename()` to enforce veto patterns.

## Risks
Inline mode helpers treat a zero POSIX mode as all bits set before applying masks; callers must understand that behavior. Refcounted ownership is manual, and every successful get or tree connection reference needs a matching put.

## Test/Build Signals
Compilation of tree connect and VFS users verifies structure access. Runtime signals include correct create and directory modes, forced mode behavior, flag checks for read-only/pipe/share features, and refcount cleanup on disconnect.
