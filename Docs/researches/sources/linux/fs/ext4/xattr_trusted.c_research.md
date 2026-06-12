# Research: sources/linux/fs/ext4/xattr_trusted.c

## Purpose

This file registers ext4's `trusted.*` xattr namespace handler. Trusted xattrs are intended for privileged kernel/user-space consumers and are only listable by callers with administrative capability.

## Important APIs/Data Structures

- `ext4_xattr_trusted_handler` is the exported `struct xattr_handler`.
- `ext4_xattr_trusted_list` gates list visibility on `capable(CAP_SYS_ADMIN)`.
- `ext4_xattr_trusted_get` and `ext4_xattr_trusted_set` call `ext4_xattr_get` and `ext4_xattr_set` using `EXT4_XATTR_INDEX_TRUSTED`.

## Control Flow

VFS listxattr calls consult the handler's `list` predicate and show trusted names only to capable callers. Get and set pass through to the core ext4 xattr engine; permission enforcement for operations beyond listing is handled by the VFS xattr framework and namespace semantics.

## Dependencies

The file depends on Linux capability checks, VFS xattr handler definitions, and ext4 core xattr functions.

## Integration Points

The handler is included in ext4's handler arrays in `xattr.c`, so the VFS can resolve `trusted.*` names and the list path can prefix stored entries correctly.

## Risks

- The list visibility check is capability-based and must stay consistent with VFS expectations for trusted xattrs.
- The file deliberately contains little validation; storage correctness relies on `xattr.c`.

## Test/Build Signals

- Runtime tests should compare `listxattr` output for privileged and unprivileged callers.
- Get/set/remove tests should validate that entries land in the trusted namespace index and survive remount/fsck cycles.
