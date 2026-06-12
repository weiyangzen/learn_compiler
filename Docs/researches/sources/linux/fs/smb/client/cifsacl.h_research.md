# Research: sources/linux/fs/smb/client/cifsacl.h

## Purpose

`cifsacl.h` defines SMB/CIFS ACL constants and wire-format helper structs used by ACL parsing and synthesis code. It bridges common SMB ACL definitions with CIFS client-specific mode masks, SMB3 security descriptor layout, ACL control flags, and special SID representations used to persist POSIX uid/gid/mode data.

## Important APIs/Data Structures

- Includes `../common/smbacl.h`, which provides shared `struct smb_ntsd`, `struct smb_acl`, `struct smb_ace`, and `struct smb_sid` definitions consumed by `cifsacl.c`.
- Defines mode masks: `ACL_OWNER_MASK`, `ACL_GROUP_MASK`, `ACL_EVERYONE_MASK`, plus bit/shift helpers for read/write/execute mapping.
- `DEFAULT_SEC_DESC_LEN` estimates a descriptor containing an NT security descriptor, DACL, and four ACE slots.
- `struct smb3_sd` mirrors MS-DTYP/MS-SMB2 self-relative security descriptor fields with spec-style names.
- `ACL_CONTROL_*` constants describe security descriptor `Control` bits such as self-relative, protected DACL/SACL, inherited ACLs, and owner/group defaulting.
- `struct smb3_acl` mirrors the SMB3 ACL header.
- `struct owner_sid` and `struct owner_group_sids` represent `S-1-5-88` owner/group SIDs used for Unix identity persistence.
- `MIN_SID_LEN` and `MIN_SEC_DESC_LEN` provide lower bounds for defensive descriptor sizing.

## Control Flow

This header has no executable control flow. Its definitions are consumed by ACL conversion functions in `cifsacl.c`, protocol operations that pass security descriptors, and any SMB3 code that needs the SMB3 self-relative ACL layout.

## Dependencies

- Depends on common SMB ACL declarations in `../common/smbacl.h`.
- Uses Linux fixed-width SMB wire types such as `__u8`, `__le16`, and `__le32`.
- Its packed structs must match protocol wire layout; they are not ordinary in-memory policy objects.

## Integration Points

- `cifsacl.c` uses the masks, descriptor length macro, `owner_sid`, and ACL revision/control constants when parsing and building security descriptors.
- `cifsglob.h` includes this header, making ACL types and constants available to global CIFS client structures.
- `cifsproto.h` exposes ACL APIs whose signatures depend on `struct smb_ace`, `struct smb_sid`, and `struct smb_ntsd`.

## Risks

- Changing packed structs or constants can break protocol compatibility with SMB2/SMB3 security descriptors.
- `DEFAULT_SEC_DESC_LEN` is a sizing aid, not a full proof of sufficient output space for every descriptor rewrite; callers still need conservative allocation.
- The special `owner_sid` layout assumes exactly three subauthorities for `S-1-5-88` Unix uid/gid/mode representation.

## Test/Build Signals

- Built transitively whenever files including `cifsacl.h` are built, primarily `cifsacl.o` and global CIFS client headers.
- Compile-time failures in ACL code are the main signal for layout/type regressions.
- Runtime validation comes through ACL mount options such as `cifsacl`, `idsfromsid`, and `modefromsid`, plus interoperability tests against SMB3 POSIX/NFS-style SID behavior.
