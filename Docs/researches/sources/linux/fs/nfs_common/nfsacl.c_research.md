# Research: sources/linux/fs/nfs_common/nfsacl.c

## Purpose
This file encodes and decodes the Solaris-style NFSv3 ACL protocol representation to and from Linux POSIX ACLs. It supports both `xdr_buf` and streaming XDR APIs.

## Important APIs/data structures
- `nfsacl_encode` and `nfsacl_decode` operate on `struct xdr_buf`.
- `nfs_stream_encode_acl` and `nfs_stream_decode_acl` operate on `struct xdr_stream`.
- `struct nfsacl_encode_desc` and `struct nfsacl_decode_desc` adapt ACL entries to `xdr_array2_desc`.
- `struct nfsacl_simple_acl` is a stack fake ACL used to add Solaris-compatible mask entries for minimal ACLs.

## Control flow
Encoding writes an entry count, optionally converts a three-entry minimal POSIX ACL into a four-entry Solaris-style ACL with `ACL_MASK`, then uses `xdr_encode_array2`. Decoding reads and bounds the entry count, decodes each ACE, validates ids and permissions, sorts entries, and removes a redundant minimal ACL mask when it matches `ACL_GROUP_OBJ`. Stream variants follow the same logic but reserve/decode through `xdr_stream`.

## Dependencies
The file depends on POSIX ACL APIs, XDR array helpers, user/group namespace conversions through `init_user_ns`, NFS ACL constants, sorting helpers, and module exports.

## Integration points
NFS client and server ACL protocol extensions use these helpers for NFSv2/v3 ACL RPCs. `nfs_common/Makefile` builds the object when `CONFIG_NFS_ACL_SUPPORT` is selected, including from `nfsd/Kconfig` ACL options.

## Risks
ACL wire compatibility is nuanced: Solaris minimal ACLs differ from Linux POSIX ACLs, ordering matters for some servers, and invalid uid/gid or permission bits must reject the decode. The encode path avoids allocation in fatal-allocation contexts by constructing the simple ACL on stack.

## Test/build signals
Build signal is `CONFIG_NFS_ACL_SUPPORT`. Runtime validation should round-trip minimal and extended ACLs, default ACL flags, invalid entry counts, invalid ids, out-of-order Solaris ACLs, stream and buffer XDR paths, and interoperability with NFSv3 ACL clients/servers.
