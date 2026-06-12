# Research: sources/linux/fs/nfsd/nfsxdr.c

## Purpose
`nfsxdr.c` implements XDR encode/decode support for NFSv2 server procedures. It converts wire-format NFSv2 arguments into NFSD request structures, converts NFSD results back to wire format, supports page-backed READ/READLINK/READDIR payloads, and releases response filehandles after encoding.

## Important APIs/Data Structures
- Primitive helpers: `svcxdr_encode_stat`, `svcxdr_decode_fhandle`, `svcxdr_encode_fattr`, `svcxdr_decode_sattr`, and filename/diroparg decoders.
- Argument decoders: `nfssvc_decode_fhandleargs`, `nfssvc_decode_sattrargs`, `nfssvc_decode_diropargs`, `nfssvc_decode_readargs`, `nfssvc_decode_writeargs`, `nfssvc_decode_createargs`, `nfssvc_decode_renameargs`, `nfssvc_decode_linkargs`, `nfssvc_decode_symlinkargs`, and `nfssvc_decode_readdirargs`.
- Result encoders: `nfssvc_encode_statres`, `nfssvc_encode_attrstatres`, `nfssvc_encode_diropres`, `nfssvc_encode_readlinkres`, `nfssvc_encode_readres`, `nfssvc_encode_readdirres`, and `nfssvc_encode_statfsres`.
- READDIR helpers: `nfssvc_encode_nfscookie` and `nfssvc_encode_entry`.
- Release callbacks: `nfssvc_release_attrstat`, `nfssvc_release_diropres`, and `nfssvc_release_readres`.

## Control Flow
Decoders consume an `xdr_stream` positioned after the RPC header. Filehandles are copied as raw `NFS_FHSIZE` bytes into initialized `svc_fh` objects. Filenames reject zero length, excessive length, embedded NUL, and slash. Attribute decoding maps NFSv2 sentinel values to `iattr` validity bits and translates uid/gid through the request user namespace.

Encoders first write an NFS status. On success they append procedure-specific payloads: attributes, filehandles, statfs fields, or page-backed opaque data. Attribute encoding maps Linux file types to NFSv2 types, munges uid/gid, constrains long symlink sizes, selects fsid through `fsid_source`, and applies delegated mtime through `lease_get_mtime`.

READDIR encoding is incremental. `nfssvc_encode_entry` patches the previous entry's cookie, encodes a present marker, fileid, name, and placeholder cookie, commits the stream, or rolls back to the starting length with `nfserr_toosmall`.

## Dependencies
- NFSD VFS and auth helpers through `vfs.h` and `auth.h`.
- XDR stream/page APIs from SUNRPC.
- Filehandle initialization and fsid source selection from `nfsfh.h`.
- User namespace ID translation and VFS stat structures.

## Integration Points
- `nfsproc.c` references these functions in `nfsd_procedures2[]`.
- `nfssvc.c` dispatch relies on decoder boolean failure to produce `rpc_garbage_args` and encoder failure to produce `rpc_system_err`.
- READ and READLINK procedure handlers prepare page pointers that these encoders publish as response payload.
- Release callbacks close response `svc_fh` lifetimes after SUNRPC encoding completes.

## Risks
- XDR buffer reservation failure must return false before partial overrun.
- NFSv2 field widths truncate sizes, inode numbers, blocks, and cookies to 32 bits; compatibility depends on established truncation behavior.
- Filename validation protects path traversal through slash and NUL rejection.
- Symlink decode uses the request head buffer and later may allocate a contiguous pathname; length and page-boundary handling are sensitive.
- READDIR rollback must restore length and cookie state precisely when an entry does not fit.

## Test/Build Signals
- NFSv2 protocol tests should exercise malformed XDR, maximum filename/data/path lengths, uid/gid namespace mapping, special file attrs, symlink sizes, READ/READLINK payload encoding, and READDIR small-buffer behavior.
- Fault injection around `xdr_reserve_space`/page payload encoding can validate encoder failure handling.
- Build inclusion is tied to NFSv2 server support.
