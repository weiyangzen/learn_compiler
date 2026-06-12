# Research: sources/linux/fs/nfsd/acl.h

## Purpose
This header declares NFSD NFSv4 ACL conversion, encoding, and helper routines shared by the server's NFSv4 ACL and XDR code.

## Important APIs/data structures
- Forward declarations cover `struct nfs4_acl`, `struct svc_fh`, `struct svc_rqst`, `struct nfsd_attrs`, and `enum nfs_ftype4`.
- `nfs4_acl_bytes` computes encoded ACL size.
- `nfs4_acl_get_whotype` and `nfs4_acl_write_who` handle special who values.
- `nfsd4_get_nfs4_acl` obtains an NFSv4 ACL for a dentry.
- `nfsd4_acl_to_attr` translates an NFSv4 ACL into NFSD attribute state.
- `sort_pacl_range` sorts ranges in POSIX ACLs.

## Control flow
The header has no runtime control flow. It defines call boundaries between ACL implementation, XDR encoding, and operation processing.

## Dependencies
It depends on NFSv4 ACL types, XDR stream APIs, POSIX ACL structures, and NFSD request/attribute types supplied by including source files.

## Integration points
NFSv4 procedure and XDR code include this header when reading or writing ACL attributes. The functions are implemented in other NFSD ACL source files and are gated by NFSv4-related build options.

## Risks
The header is part of the server's ACL ABI within NFSD. Prototype changes ripple into XDR and attribute code. ACL byte sizing and who-value encoding directly affect wire compatibility.

## Test/build signals
Build signals are successful NFSD NFSv4 ACL compilation. Runtime validation should cover GETATTR/SETATTR ACL operations, special who encodings, POSIX ACL sorting, and ACL-to-attribute conversion for different file types.
