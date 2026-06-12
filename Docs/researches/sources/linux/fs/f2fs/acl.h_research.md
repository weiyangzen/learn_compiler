# Research: sources/linux/fs/f2fs/acl.h

## Purpose

This header defines F2FS POSIX ACL on-disk structures and exposes ACL operation prototypes or stubs depending on build configuration.

## Important APIs/Data Structures

- `F2FS_ACL_VERSION` identifies the serialized ACL format.
- `struct f2fs_acl_header` stores the version.
- `struct f2fs_acl_entry_short` stores tag and permission for ACL entries without an id.
- `struct f2fs_acl_entry` stores tag, permission, and uid/gid id for named user/group entries.
- When `CONFIG_F2FS_FS_POSIX_ACL` is enabled, the header declares `f2fs_get_acl`, `f2fs_set_acl`, and `f2fs_init_acl`; otherwise it maps get/set to `NULL` and makes initialization a no-op.

## Control Flow

The header itself has no runtime control flow, but it determines whether F2FS inode operations can call real ACL functions. In non-ACL builds, inode creation skips ACL initialization and VFS ACL hooks are absent.

## Dependencies

The header depends on Linux `posix_acl_xattr` definitions for ACL tag and xattr semantics. The implementation in `acl.c` depends on these structures matching the serialized xattr format.

## Integration Points

- Included by F2FS ACL implementation and by F2FS inode operation setup.
- The serialized structs are used by `acl.c` to convert between F2FS xattr bytes and VFS `struct posix_acl`.

## Risks

- The struct layout is on-disk ABI for F2FS ACL xattrs; field size or ordering changes would break compatibility.
- Conditional stubs must stay consistent with call sites so ACL-disabled builds do not reference missing symbols.

## Test/Build Signals

- Compile both ACL-enabled and ACL-disabled configurations.
- Runtime ACL tests validate that serialized xattr bytes use version `0x0001` and preserve named user/group ids.
