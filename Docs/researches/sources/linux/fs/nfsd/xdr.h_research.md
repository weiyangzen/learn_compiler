# Research: sources/linux/fs/nfsd/xdr.h

## Purpose
`xdr.h` defines the server-side NFSv2 XDR argument and result structures plus decode, encode, release, and readdir entry helper prototypes. It is the type contract between NFSv2 RPC dispatch/procedure code and the XDR implementation.

## Important APIs/Data Structures
- Request structs include `nfsd_fhandle`, `nfsd_sattrargs`, `nfsd_diropargs`, `nfsd_readargs`, `nfsd_writeargs`, `nfsd_createargs`, `nfsd_renameargs`, `nfsd_linkargs`, `nfsd_symlinkargs`, `nfsd_readdirargs`, and `nfsd_stat`.
- Result structs include `nfsd_attrstat`, `nfsd_diropres`, `nfsd_readlinkres`, `nfsd_readres`, `nfsd_readdirres`, and `nfsd_statfsres`.
- `union nfsd_xdrstore` defines the maximum per-request storage used for NFSv2 argument decoding, with `NFS2_SVC_XDRSIZE` exposing its size.
- Decode prototypes are named `nfssvc_decode_*`; encode prototypes are named `nfssvc_encode_*`.
- Release helpers include `nfssvc_release_attrstat`, `nfssvc_release_diropres`, and `nfssvc_release_readres`.
- Shared helper prototypes include `svcxdr_decode_fhandle`, `svcxdr_encode_stat`, `svcxdr_encode_fattr`, `nfssvc_encode_nfscookie`, and `nfssvc_encode_entry`.

## Control Flow
The RPC layer allocates storage described by `NFS2_SVC_XDRSIZE`, invokes the matching `nfssvc_decode_*` function to populate an argument struct, the NFSv2 procedure handler performs VFS work, and the matching `nfssvc_encode_*` function serializes the result. Readdir uses `nfsd_readdirres` with an `xdr_stream`, `xdr_buf`, common readdir state, and cookie offset so that directory entries can be emitted incrementally into the reply.

## Dependencies
The header includes `<linux/vfs.h>`, `nfsd.h`, and `nfsfh.h`. It depends on `struct svc_fh`, `struct svc_rqst`, `struct xdr_stream`, `struct xdr_buf`, `struct kstat`, `struct kstatfs`, `struct readdir_cd`, `struct page`, `struct kvec`, and NFS status constants.

## Integration Points
- NFSv2 procedure code consumes the argument/result structs and calls VFS helpers declared in `vfs.h`.
- ACL support for NFSv2 reuses the `svcxdr_*` helper prototypes.
- The XDR implementation uses the release helpers to drop file-handle and page references after replies are encoded.
- Readdir callback integration flows through `nfssvc_encode_entry`, which matches the `nfsd_filldir_t` style used by `vfs.c`.

## Risks
- Struct fields must match NFSv2 wire semantics, including 32-bit offsets and counts; widening or reordering is only safe for in-memory use if all users agree.
- `union nfsd_xdrstore` must stay large enough for all decoded argument types or RPC request storage can overflow.
- Page and file-handle references in read and dirop results require correct release callbacks.
- Readdir cookie encoding and `cookie_offset` handling are protocol-sensitive and can affect client directory iteration.

## Test/Build Signals
- Build coverage comes from enabling NFSv2 server support and compiling the NFSv2 XDR/procedure files.
- Runtime signals include NFSv2 getattr, lookup, read, write, create, rename, link, symlink, readdir, readlink, and statfs requests.
- Readdir tests should cover full replies, small reply buffers, and cookie continuation.
