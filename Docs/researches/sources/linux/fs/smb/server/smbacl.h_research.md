# Research: sources/linux/fs/smb/server/smbacl.h

## Purpose
Declares KSMBD ACL conversion interfaces, security descriptor flags, POSIX ACL state containers, and idmapped UID/GID translation helpers.

## Important APIs/Data Structures
`struct smb_fattr` carries translated UID, GID, mode, desired access, access ACL, and default ACL. `struct posix_acl_state` and related arrays accumulate allow/deny state for owner, group, other, named users, named groups, and mask entries. The header exposes parsing, building, inheritance, permission-checking, and security-info update APIs.

## Control Flow
Callers populate `smb_fattr` from inode state, invoke descriptor parse/build routines, then consume resulting POSIX ACLs or descriptor buffers. Inline translation helpers apply `mnt_idmap` conversion before returning userspace-visible IDs for SMB SID construction.

## Dependencies
Includes common SMB ACL definitions, Linux VFS/namei/POSIX ACL/idmapping headers, and KSMBD tree-connect declarations.

## Integration Points
Used by `smbacl.c`, VFS xattr hashing, security descriptor get/set commands, and ACL initialization/inheritance helpers in `vfs.c`.

## Risks
The security descriptor flags mirror Windows wire semantics; incorrect values alter ACL inheritance or DACL presence behavior. The flexible POSIX ACL state arrays require allocation sized to ACE counts. Translation helpers assume `init_user_ns` as KSMBD's userspace identity namespace.

## Test/Build Signals
Builds with `CONFIG_FS_POSIX_ACL` on and off are important. Runtime signals include ACL set/get round trips, idmapped mount ownership display, default ACL inheritance, and permission denial/allow behavior for named ACL users or groups.
