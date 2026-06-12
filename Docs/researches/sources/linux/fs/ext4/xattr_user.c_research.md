# Research: sources/linux/fs/ext4/xattr_user.c

## Purpose

This file registers ext4's `user.*` xattr namespace handler. It connects the VFS user xattr prefix to ext4's user namespace index and enforces the ext4 `XATTR_USER` mount option.

## Important APIs/Data Structures

- `ext4_xattr_user_handler` is the exported `struct xattr_handler`.
- `ext4_xattr_user_list` checks whether user xattrs are listable.
- `ext4_xattr_user_get` and `ext4_xattr_user_set` dispatch to `ext4_xattr_get` and `ext4_xattr_set` with `EXT4_XATTR_INDEX_USER`.

## Control Flow

List, get, and set all consult the `XATTR_USER` mount option. If disabled, get/set return `-EOPNOTSUPP` and list filtering hides the namespace. If enabled, operations are delegated to the core xattr implementation.

## Dependencies

The file depends on ext4 mount-option helpers, VFS xattr handler contracts, and the core ext4 xattr get/set functions.

## Integration Points

The handler appears in `ext4_xattr_handlers` and `ext4_xattr_handler_map`, making it the normal VFS route for `user.*` attributes on ext4.

## Risks

- Mount-option behavior is user-visible; relaxing or tightening this gate changes compatibility.
- Name/value size, journaling, and corruption handling are entirely delegated to `xattr.c`.

## Test/Build Signals

- Test with `user_xattr` enabled and disabled.
- Verify `setfattr`, `getfattr`, `listxattr`, replace/create flags, and removal for `user.*` names.
