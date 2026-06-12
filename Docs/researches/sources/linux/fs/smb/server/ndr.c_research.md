# Research: sources/linux/fs/smb/server/ndr.c

## Purpose
Encodes and decodes ksmbd xattr payloads using a compact little-endian NDR-style byte stream for DOS attributes, POSIX ACL metadata, and NT ACL security descriptor storage.

## Important APIs/Data Structures
- `struct ndr`: mutable blob with `data`, `offset`, and `length`.
- Primitive helpers: `ndr_write_int16/32/64`, `ndr_write_bytes`, `ndr_write_string`, and matching read helpers.
- `try_to_realloc_ndr_blob`: grows encode buffers in 1024-byte increments.
- `ndr_encode_dos_attr` and `ndr_decode_dos_attr`: serialize/parse `struct xattr_dos_attrib` versions 3 and 4.
- `ndr_encode_posix_acl`: serializes access/default ACL references, owner/group ids, mode, and ACL entries.
- `ndr_encode_v4_ntacl`, `ndr_decode_v4_ntacl`, and `ndr_encode_v3_ntacl`: encode/decode NT ACL xattr formats and embedded security descriptor bytes.

## Control Flow
Encode entry points initialize `n->offset`, allocate `n->data`, write fixed fields in protocol order, align selected sections, and return the first write error. Decode entry points reset `offset`, read fields with bounds checks, validate versions or descriptions, allocate destination buffers where needed, and return `-EINVAL` or `-ENOMEM` on invalid input or allocation failure.

## Dependencies
- Linux allocation and filesystem types.
- `glob.h` for allocation flags and debug support.
- `ndr.h` for public declarations and `struct ndr`.
- Xattr structures such as `xattr_dos_attrib`, `xattr_smb_acl`, and `xattr_ntacl`.
- Kernel idmapping helpers for owner/group serialization.

## Integration Points
- VFS/xattr paths use these routines to persist and recover SMB-visible DOS attributes and ACLs.
- Security descriptor handling consumes the encoded NT ACL blobs.
- POSIX ACL encoding bridges inode id/mode data with SMB xattr metadata.

## Risks
- Encode error paths do not free partially allocated `n->data`; callers must handle cleanup.
- Reads rely on `n->length` being set to the actual xattr blob size before decoding.
- Alignment and duplicate version fields are format-sensitive; small ordering changes can break compatibility with existing xattrs.
- `ndr_decode_v4_ntacl` reads a fixed 10-byte description before validating `"posix_acl"`, so descriptor buffers must be sized appropriately by callers.

## Test/Build Signals
- Kernel build catches xattr structure or idmapping API drift.
- Round-trip xattr tests for DOS attributes, POSIX ACLs, and NT ACLs should compare decoded fields against encoded inputs.
- Fuzz or malformed-xattr tests should cover short buffers, mismatched versions, unsupported versions, and invalid ACL descriptions.
