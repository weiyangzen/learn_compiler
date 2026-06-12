# Research: sources/linux/fs/ext4/xattr_hurd.c

## Purpose

This file registers the ext4 xattr handler for GNU/Hurd extended attributes. It maps the VFS Hurd xattr prefix to ext4's reserved Hurd namespace index.

## Important APIs/Data Structures

- `ext4_xattr_hurd_handler` is the exported `struct xattr_handler`.
- `ext4_xattr_hurd_list` decides whether Hurd attributes are visible in listxattr output.
- `ext4_xattr_hurd_get` and `ext4_xattr_hurd_set` dispatch to `ext4_xattr_get` and `ext4_xattr_set` using `EXT4_XATTR_INDEX_HURD`.

## Control Flow

Listing first checks the superblock `XATTR_USER` mount option. Get and set also reject the operation with `-EOPNOTSUPP` when `XATTR_USER` is disabled. Otherwise, the operation is passed unchanged to the core ext4 xattr engine with the Hurd namespace index.

## Dependencies

The handler depends on ext4 mount-option helpers from `ext4.h`, namespace definitions and core APIs from `xattr.h`, and the VFS xattr handler contract.

## Integration Points

`xattr.c` includes this handler in `ext4_xattr_handler_map` and `ext4_xattr_handlers`, making it available for VFS xattr dispatch and list filtering.

## Risks

- Hurd attributes are gated by the same `XATTR_USER` option as user attributes. Changing this relationship would alter user-visible mount semantics.
- The file performs no name validation beyond what the VFS/core ext4 layer does.

## Test/Build Signals

- Build signal is straightforward ext4 compilation with this handler exported.
- Runtime checks should verify list/get/set behavior with `user_xattr` enabled and disabled, and confirm attributes are stored under `EXT4_XATTR_INDEX_HURD`.
