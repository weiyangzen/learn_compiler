# Research: sources/linux/fs/ext2/xattr_user.c

## Purpose
This file implements ext2 support for user-visible `user.*` extended attributes.

## Important APIs and Data Structures
It defines `ext2_xattr_user_handler` with `XATTR_USER_PREFIX`. The list/get/set helpers gate behavior on the `XATTR_USER` mount option and use `EXT2_XATTR_INDEX_USER` when delegating to the ext2 xattr core.

## Control Flow
List checks `test_opt(dentry->d_sb, XATTR_USER)`. Get and set reject operations with `-EOPNOTSUPP` unless the mount option is enabled, then call `ext2_xattr_get()` or `ext2_xattr_set()`.

## Dependencies
The file depends on ext2 mount-option helpers from `ext2.h`, shared xattr declarations from `xattr.h`, and the Linux xattr handler interface.

## Integration Points
`xattr.c` includes this handler in `ext2_xattr_handlers` and maps namespace index `EXT2_XATTR_INDEX_USER` to it. `super.c` parses `(no)user_xattr` and default mount options that control this file's checks.

## Risks
Mount-option gating is user-visible and affects compatibility with tools that expect `user.*` xattrs. A mismatch between list and get/set checks would make attributes appear or disappear inconsistently.

## Test and Build Signals
Build with `CONFIG_EXT2_FS_XATTR`. Runtime tests should mount with `user_xattr` and `nouser_xattr`, then verify listing, get, set, replace, create, and delete behavior for `user.*` attributes.
