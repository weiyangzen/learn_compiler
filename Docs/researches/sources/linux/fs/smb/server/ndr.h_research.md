# Research: sources/linux/fs/smb/server/ndr.h

## Purpose
Defines the public NDR blob container and declares encode/decode helpers for ksmbd DOS attributes, POSIX ACLs, and NT ACL xattr formats.

## Important APIs/Data Structures
- `struct ndr`: buffer pointer plus current offset and total length.
- `NDR_NTSD_OFFSETOF`: fixed offset constant for NT security descriptor-related blobs.
- `ndr_encode_dos_attr` and `ndr_decode_dos_attr`.
- `ndr_encode_posix_acl`.
- `ndr_encode_v4_ntacl`, `ndr_encode_v3_ntacl`, and `ndr_decode_v4_ntacl`.

## Control Flow
The header has no runtime control flow. Callers provide an `ndr` object, and implementations allocate or consume `n->data` while advancing `n->offset`.

## Dependencies
- Uses forward-visible kernel and ksmbd types in prototypes: `xattr_dos_attrib`, `mnt_idmap`, `inode`, `xattr_smb_acl`, and `xattr_ntacl`.
- Implementations depend on little-endian conversion, allocation, and xattr/security descriptor definitions.

## Integration Points
- Included by xattr and VFS code that needs to serialize SMB metadata.
- `ndr.c` is the implementation unit for all declarations.
- Security descriptor and ACL code depend on the stable layout implied by these prototypes.

## Risks
- `struct ndr` exposes raw mutable fields, so callers can pass inconsistent `offset`/`length` state.
- Return-buffer ownership is not explicit in the header; encode callers must know that implementations allocate `n->data`.
- Format constants and function signatures are storage-compatibility boundaries for existing xattrs.

## Test/Build Signals
- Build failures show prototype drift between xattr callers and `ndr.c`.
- ACL and DOS attribute persistence tests validate that callers initialize and free `struct ndr` correctly.
