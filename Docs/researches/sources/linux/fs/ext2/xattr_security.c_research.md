# Research: sources/linux/fs/ext2/xattr_security.c

## Purpose
This file implements ext2 support for `security.*` extended attributes and initial security label creation.

## Important APIs and Data Structures
It defines `ext2_xattr_security_handler` with `XATTR_SECURITY_PREFIX`, plus `ext2_init_security()`. Internal helpers route get/set operations to `ext2_xattr_get()` and `ext2_xattr_set()` with `EXT2_XATTR_INDEX_SECURITY`; `ext2_initxattrs()` applies a security-provided xattr array to a new inode.

## Control Flow
VFS xattr operations call the handler get/set methods. New inode initialization calls `security_inode_init_security()`, which invokes `ext2_initxattrs()` for each label returned by the active LSM. The loop stops on the first negative error.

## Dependencies
The file depends on ext2 xattr core code, `<linux/security.h>`, and the Linux xattr handler interface. It is compiled only when ext2 security-label support is enabled.

## Integration Points
`xattr.c` includes this handler in the ext2 handler map under `EXT2_XATTR_INDEX_SECURITY`. Inode creation paths call `ext2_init_security()` through the declaration in `xattr.h`.

## Risks
Security labels are policy-critical; failures during initialization can block inode creation or create unlabeled files depending on caller handling. The helper applies labels one by one without rollback on later failure.

## Test and Build Signals
Build with `CONFIG_EXT2_FS_SECURITY`. Runtime signals include SELinux or another LSM creating labels on new files, get/set/list behavior for `security.*`, and correct error propagation when xattr storage is unavailable or full.
