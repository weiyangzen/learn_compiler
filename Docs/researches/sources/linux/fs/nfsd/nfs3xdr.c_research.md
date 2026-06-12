# Research: sources/linux/fs/nfsd/nfs3xdr.c

## Purpose
`nfs3xdr.c` implements XDR decoding and encoding for NFSv3 server requests and responses.

## Important APIs/Data Structures
- Public decode functions include filehandle, setattr, dirop, access, read, write, create, mkdir, symlink, mknod, rename, link, readdir, readdirplus, and commit argument decoders.
- Public encode functions include GETATTR, WCC status, LOOKUP, ACCESS, READLINK, READ, WRITE, CREATE, RENAME, LINK, READDIR, FSSTAT, FSINFO, PATHCONF, and COMMIT result encoders.
- `svcxdr_decode_nfs_fh3()`, `svcxdr_encode_nfsstat3()`, and `svcxdr_encode_post_op_attr()` are shared helpers.
- READDIR helpers include `nfs3svc_encode_cookie3()`, `nfs3svc_encode_entry3()`, and `nfs3svc_encode_entryplus3()`.
- Release helpers drop one or two response filehandles.

## Control Flow
Decoders consume request fields from an `xdr_stream`, validate filehandle sizes, names, enum values, counts, and embedded opaque data, then populate request structs used by `nfs3proc.c`. Attribute decoding builds `iattr` masks only for valid ids and requested fields. Write decoding clamps payload to service max payload and creates an xdr subsegment for the data.

Encoders write NFS status first, then conditionally encode success or failure payloads. Attribute and weak cache consistency helpers fetch current attributes when possible and emit absent/present discriminators. Read and readlink replies splice page-backed payloads into the response. READDIR encoding writes entries into a page-backed `xdr_buf`, backpatches cookies, rolls back partial entries on insufficient space, and optionally composes per-entry filehandles and attributes for READDIRPLUS.

## Dependencies
- SunRPC XDR stream, page payload, and service transport helpers.
- NFSD filehandle, export, auth/user namespace, and VFS helpers.
- Kernel VFS attribute/stat structures and filesystem constants.

## Integration Points
- Procedure table entries in `nfs3proc.c` call these functions to decode requests and encode replies.
- NFSACL v2/v3 code reuses several NFSv3 XDR helpers and structs.
- READDIR callbacks are passed into `nfsd_readdir()`.

## Risks
- XDR length, padding, and present/absent discriminators must match RFC 1813 exactly.
- Filehandle and filename validation prevents malformed handles, empty names, embedded NULs, and slash-separated names.
- READDIR cookie backpatching must be kept consistent with page-buffer rollback on `nfserr_toosmall`.
- `svcxdr_encode_post_op_attr()` can emit absent attributes after stale handles or failed getattr; callers must tolerate that.
- User/group id encoding depends on the request's NFSD user namespace.

## Test/Build Signals
- Unit-like protocol tests should round-trip every NFSv3 operation through XDR decode and encode.
- Runtime tests should include malformed requests, oversized writes, page-backed reads, weak cache consistency data after mutations, READDIR buffer exhaustion, and READDIRPLUS filehandle composition.
