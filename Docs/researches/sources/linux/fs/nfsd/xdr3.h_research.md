# Research: sources/linux/fs/nfsd/xdr3.h

## Purpose
`xdr3.h` defines the server-side NFSv3 XDR argument/result contract. It extends the NFSv2 model with 64-bit offsets, weak-cache-consistency-bearing results, ACCESS/FSSTAT/FSINFO/PATHCONF/COMMIT, create modes, mknod, readdirplus, and optional POSIX ACL request/result types.

## Important APIs/Data Structures
- Request structs cover setattr with guard time, directory operations, access, read, write, create, mknod, rename, link, symlink, readdir, commit, getacl, and setacl.
- Result structs include `nfsd3_attrstat`, `nfsd3_diropres`, `nfsd3_accessres`, `nfsd3_readlinkres`, `nfsd3_readres`, `nfsd3_writeres`, `nfsd3_renameres`, `nfsd3_linkres`, `nfsd3_readdirres`, `nfsd3_fsstatres`, `nfsd3_fsinfores`, `nfsd3_pathconfres`, `nfsd3_commitres`, and `nfsd3_getaclres`.
- `union nfsd3_xdrstore` and `NFS3_SVC_XDRSIZE` define per-request storage requirements.
- Decode prototypes use the `nfs3svc_decode_*` prefix; encode prototypes use `nfs3svc_encode_*`.
- Release helpers `nfs3svc_release_fhandle` and `nfs3svc_release_fhandle2` clean up one or two file handles in results.
- Readdir helpers `nfs3svc_encode_cookie3`, `nfs3svc_encode_entry3`, and `nfs3svc_encode_entryplus3` support ordinary and plus directory replies.
- ACL helper prototypes include `svcxdr_decode_nfs_fh3`, `svcxdr_encode_nfsstat3`, and `svcxdr_encode_post_op_attr`.

## Control Flow
NFSv3 RPC dispatch decodes into one of these request structs, procedure code invokes nfsd VFS helpers, then the encoder serializes status plus post-operation attributes, weak-cache-consistency data, verifiers, or directory entries. Read and write arguments carry 64-bit offsets. Write and commit responses carry the server write verifier. Readdir and readdirplus maintain an XDR stream, directory-list buffer, scratch file handle, common directory state, and current request pointer.

## Dependencies
This header includes `xdr.h` and therefore inherits the NFSv2 XDR and nfsd file-handle dependencies. It also depends on POSIX ACL declarations, `struct xdr_netobj`, `struct kstat`, `struct kstatfs`, `struct page`, `struct svc_rqst`, `struct xdr_stream`, and NFSv3/NFSv4 access constants where xattr-like NFSv4 access bits are conditionally included.

## Integration Points
- NFSv3 procedure handlers use these structs and prototypes around calls into `vfs.c`.
- `vfs.c` includes `xdr3.h` for protocol constants and types used in access mapping.
- ACL support uses the getacl/setacl request and result structs plus shared helper encoders.
- Readdirplus integrates directory enumeration with file-handle composition and post-op attributes.

## Risks
- The result structs often carry file handles that need explicit release; missed releases leak references.
- COMMIT and WRITE verifier handling must remain aligned with `vfs.c` write-verifier reset behavior.
- ACCESS maps differ by file type and include conditional NFSv4 xattr access bits, so mismatched constants can produce incorrect permission answers.
- Readdirplus reply sizing is sensitive because it combines names, cookies, handles, and attributes.

## Test/Build Signals
- Build coverage requires NFSv3 server support and optional NFSv3 ACL support for ACL structs and helpers.
- Runtime validation should exercise guarded SETATTR, ACCESS, 64-bit READ/WRITE, unstable writes plus COMMIT, CREATE modes, MKNOD, READDIR and READDIRPLUS, FSSTAT, FSINFO, PATHCONF, and ACL get/set paths.
- Directory iteration tests should include small `count` limits and continuation cookies.
