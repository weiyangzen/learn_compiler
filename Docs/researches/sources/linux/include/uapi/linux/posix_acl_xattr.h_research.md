# Research: sources/linux/include/uapi/linux/posix_acl_xattr.h

## Purpose
Defines the on-disk/userspace extended-attribute representation for POSIX ACLs.

## Important APIs/Data Structures
`POSIX_ACL_XATTR_VERSION`, `struct posix_acl_xattr_entry`, and `struct posix_acl_xattr_header` describe the serialized ACL version and flexible entry list, using little-endian fields for tag, permissions, and qualifier id.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: `posix_acl_xattr_entry`, `posix_acl_xattr_header`. Representative enums: none found in this header. Representative macros: `__UAPI_POSIX_ACL_XATTR_H`, `POSIX_ACL_XATTR_VERSION`, `ACL_UNDEFINED_ID`.

## Control Flow
Userspace reads or writes ACL xattrs; the kernel converts between this serialized structure and internal ACL objects, validating version and entry count from the xattr size.

## Dependencies
Includes `linux/types.h` and relies on endian-specific fixed-width UAPI types such as `__le16` and `__le32`. Direct includes: `linux/types.h`. Include guard: `__UAPI_POSIX_ACL_XATTR_H`.

## Integration Points
Used by filesystem xattr handlers, libacl-compatible tools, archive utilities, and backup/restore software that stores `system.posix_acl_*` attributes.

## Risks
Flexible-array sizing and endian interpretation are the main risks. The version field and entry layout are persistent ABI and must not change silently.

## Test/Build Signals
Signals include ACL xattr round-trip tests, malformed-size rejection, endian-aware decode tests, and userspace compile checks.
