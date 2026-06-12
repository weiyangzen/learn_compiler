# Research: sources/linux/fs/smb/common/smbacl.h

## Purpose
This header defines shared SMB/Windows security descriptor, SID, ACL, and ACE wire-layout types. It gives SMB code a packed representation of NT security metadata that can be exchanged with clients and mapped to local access-control behavior.

## Important APIs/Data Structures
Key constants include `NUM_AUTHS`, `SID_MAX_SUB_AUTHORITIES`, ACE type values, ACE inheritance/audit flags, SID string sizing helpers, and `DOMAIN_USER_RID_LE`. Important packed structures are `struct smb_ntsd` for security descriptor offsets, `struct smb_sid` for SID authority/subauthority data, `struct smb_acl` for ACL headers, and `struct smb_ace` for ACE records carrying type, flags, access mask, and SID.

## Control Flow
There is no runtime flow in this header. Consumers parse or construct a security descriptor by reading the descriptor offsets, then walking ACL headers and ACE entries. SID string conversion and mode/owner mapping code elsewhere relies on the fixed maximum sizes declared here.

## Dependencies
The header depends on Linux fixed-width/endian types such as `__u8`, `__le16`, `__le32`, and on `cpu_to_le32()` for `DOMAIN_USER_RID_LE`. It intentionally uses `__packed` to match protocol layout rather than compiler-native layout.

## Integration Points
It integrates with SMB server ACL handling, security descriptor query/set operations, and common SMB client/server definitions. The structures are also natural inputs to VFS ACL/xattr translation code outside this file set.

## Risks
Layout drift is the highest risk: removing packing or changing field order would corrupt on-wire descriptors. Consumers must validate `num_subauth`, ACE sizes, and descriptor offsets before walking variable-length buffers to avoid overreads.

## Test/Build Signals
Build signals are successful compilation of ACL users with packed struct definitions. Runtime signals include round-trip tests for security descriptor query/set, SID string conversion boundaries, ACE inheritance flags, and malformed ACL buffers with oversized subauthority or ACE counts.
