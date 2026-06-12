# Research: sources/linux/include/linux/posix_acl_xattr.h

## Purpose
Declares conversion helpers between in-kernel POSIX ACLs and xattr wire-format ACLs.

## Important APIs/data structures
Inline helpers `posix_acl_xattr_size()` and `posix_acl_xattr_count()` compute serialized ACL sizes and entry counts. `posix_acl_from_xattr()` parses xattr data into `struct posix_acl`, and `posix_acl_to_xattr()` serializes ACLs. `posix_acl_xattr_name()` maps ACL type to xattr name, while `posix_acl_type()` maps xattr name back to ACL type. Legacy no-op xattr handlers are declared.

## Control flow
Filesystem xattr handlers receive a named ACL xattr, determine ACL type, validate serialized size/count, convert to or from kernel ACL representation, and pass results to VFS ACL operations.

## Dependencies
The header includes UAPI xattr and POSIX ACL xattr structures plus `linux/posix_acl.h`.

## Integration points
VFS xattr code, filesystem ACL handlers, user namespaces, and POSIX ACL core functions use these conversions.

## Risks
Malformed xattr sizes return `-1` from count calculation. With `CONFIG_FS_POSIX_ACL` disabled, parsing returns `ERR_PTR(-EOPNOTSUPP)` while serialization remains declared externally.

## Test/build signals
Build ACL-enabled and disabled filesystem configurations. Tests should cover access/default xattr names, invalid sizes, empty ACLs, namespace ID translation, and legacy handler behavior.
