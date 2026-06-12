# Research: sources/linux/fs/file_attr.c

## Purpose
This file implements VFS helpers and syscalls for miscellaneous file attributes. It bridges legacy `FS_IOC_GETFLAGS`/`FS_IOC_SETFLAGS`, `FS_IOC_FSGETXATTR`/`FS_IOC_FSSETXATTR`, and the newer `file_getattr`/`file_setattr` syscall structures.

## Important APIs/Data Structures
Important APIs are `fileattr_fill_xflags()`, `fileattr_fill_flags()`, `vfs_fileattr_get()`, `vfs_fileattr_set()`, `copy_fsxattr_to_user()`, `ioctl_getflags()`, `ioctl_setflags()`, `ioctl_fsgetxattr()`, `ioctl_fssetxattr()`, `file_getattr`, and `file_setattr`. Core data structures are `struct file_kattr`, `struct fsxattr`, and `struct file_attr`.

## Control Flow
Get operations call `vfs_fileattr_get()`, which checks for `inode->i_op->fileattr_get`, runs the security hook, and delegates to the filesystem. User copies then translate `file_kattr` into either `fsxattr` or `file_attr`.

Set operations first copy and validate user input, request write access on the mount, and call `vfs_fileattr_set()`. That helper checks ownership or capability, locks the inode, fetches current attributes, fills unspecified fields from the old state, validates policy in `fileattr_set_prepare()`, calls the security hook, delegates to `inode->i_op->fileattr_set()`, and emits `fsnotify_xattr()`.

## Dependencies
Dependencies include inode operations, security hooks, fscrypt flag preparation, mount write accounting, name lookup, idmapped mount ownership checks, project quota ID helpers, and user-copy helpers.

## Integration Points
Filesystems integrate by implementing `fileattr_get` and `fileattr_set` inode operations. Syscall lookup integrates with `AT_SYMLINK_NOFOLLOW` and `AT_EMPTY_PATH`. The ioctl helpers are consumed by generic ioctl dispatch in the broader VFS.

## Risks
Risks include allowing immutable/append-only flag changes without capability, accepting invalid project IDs in non-init namespaces, applying extent-size flags to invalid file types, and losing readonly xflag semantics. The code rejects unknown masks, strips readonly xflags for set paths, and serializes changes with `inode_lock()`.

## Test/Build Signals
Build signals include syscall definitions and exported helpers. Runtime signals include `-ENOIOCTLCMD` internally, translated to `-EOPNOTSUPP` for new syscalls, `-EPERM` for ownership/capability failures, `-EINVAL` for invalid combinations, `-E2BIG` for oversized extensible structs, and `-EFAULT` for user-copy failures.
