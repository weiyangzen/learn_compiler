# Research: sources/linux/include/uapi/linux/posix_acl.h

## Purpose
Defines common POSIX ACL type, tag, and permission constants used by filesystem and xattr ABIs.

## Important APIs/Data Structures
Important constants include `ACL_UNDEFINED_ID`, ACL object types (`ACL_TYPE_ACCESS`, `ACL_TYPE_DEFAULT`), entry tags (`ACL_USER_OBJ`, `ACL_USER`, `ACL_GROUP_OBJ`, `ACL_GROUP`, `ACL_MASK`, `ACL_OTHER`), and permission bits (`ACL_READ`, `ACL_WRITE`, `ACL_EXECUTE`).

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: none found in this header. Representative enums: none found in this header. Representative macros: `__UAPI_POSIX_ACL_H`, `ACL_UNDEFINED_ID`, `ACL_TYPE_ACCESS`, `ACL_TYPE_DEFAULT`, `ACL_USER_OBJ`, `ACL_USER`, `ACL_GROUP_OBJ`, `ACL_GROUP`, `ACL_MASK`, `ACL_OTHER`, `ACL_READ`, `ACL_WRITE`, `ACL_EXECUTE`.

## Control Flow
Filesystem tools map ACL entries to these tags and permission bits, often together with xattr serialization from `posix_acl_xattr.h`; the kernel validates the tags and applies ACL permission checks.

## Dependencies
Standalone macro header with only an include guard. Include guard: `__UAPI_POSIX_ACL_H`.

## Integration Points
Shared by filesystem implementations, ACL utilities, tar/backup tools that preserve ACLs, and extended-attribute encoding logic.

## Risks
Numeric constants are externally visible in stored metadata and userspace tools. Changing them would corrupt interpretation of ACL entries or permissions.

## Test/Build Signals
Signals include UAPI compile tests, filesystem ACL selftests, xattr round-trip tests, and compatibility checks with existing ACL utilities.
