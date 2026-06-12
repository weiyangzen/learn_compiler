# Research: sources/linux/fs/nfs/nfs42xdr.c

## Purpose

This file defines the XDR encode/decode implementation and size accounting for NFSv4.2 client compound operations. It serializes procedure arguments created by `nfs42proc.c`, prepares reply page buffers for operations with bulk data, decodes server replies, and provides overhead constants used to cap xattr payload sizes against negotiated session channel limits.

## Important APIs and Data Structures

- Size macros such as `NFS4_enc_copy_sz`, `NFS4_dec_read_plus_sz`, and `encode_getxattr_maxsz` describe maximum compound request/reply sizes.
- Exported constants `nfs42_maxsetxattr_overhead`, `nfs42_maxgetxattr_overhead`, and `nfs42_maxlistxattrs_overhead` are used by session setup to limit xattr sizes.
- Encoder functions include `nfs4_xdr_enc_allocate()`, `nfs4_xdr_enc_copy()`, `nfs4_xdr_enc_read_plus()`, `nfs4_xdr_enc_setxattr()`, `nfs4_xdr_enc_getxattr()`, and related NFSv4.2 procedures.
- Decoder functions include `nfs4_xdr_dec_copy()`, `nfs4_xdr_dec_read_plus()`, `nfs4_xdr_dec_listxattrs()`, and matching decode routines for all encoded operations.
- Internal helper structures include `struct read_plus_segment`, which normalizes `READ_PLUS` data and hole segments before moving or zeroing reply data into page buffers.

## Control Flow

Each encoder builds a compound RPC in the same order the procedure layer expects: `encode_compound_hdr()`, `encode_sequence()`, one or more `encode_putfh()`/`encode_savefh()` calls, the operation-specific payload, optional `GETATTR` or `COMMIT`, then `encode_nops()`. Operations that return bulk data, including `READ_PLUS`, `GETXATTR`, and `LISTXATTRS`, call `rpc_prepare_reply_pages()` to direct decoded payloads into caller-provided pages.

Each decoder reverses the compound order: decode compound header, sequence, filehandle operations, the operation result, and optional trailing `GETATTR`/`COMMIT`. Operation decoders convert NFS protocol status into Linux errors where required. `decode_copy()` handles `NFS4ERR_OFFLOAD_NO_REQS` by decoding server copy requirements. `decode_listxattrs()` maps `NFS4ERR_TOOSMALL` to `-ERANGE`, turns `NFS4ERR_NOXATTR` into an empty successful result, and prefixes decoded names with `user.`.

`READ_PLUS` decoding first records all server segments, sets the page length to the requested count, and processes segments in reverse so moving XDR subsegments does not corrupt later source positions. Hole segments zero the target range; data segments move bytes from the XDR receive buffer into the reply pages.

## Dependencies

The file depends on NFSv4 core XDR helpers such as `encode_sequence()`, `decode_sequence()`, `encode_putfh()`, `decode_getfattr()`, `decode_commit()`, XDR stream helpers, RPC page-buffer setup, NFSv4.2 argument/result structures from `nfs42.h`, and NFS constants from NFS protocol headers. Its functions are selected through the `nfs4_procedures[]` table defined in the broader NFSv4 XDR/procedure layer.

## Integration Points

- `nfs42proc.c` fills the argument/result structures that these encoders and decoders consume.
- `nfs4client.c` uses xattr overhead constants during `nfs4_session_limit_xasize()`.
- `nfs4file.c` indirectly depends on these codecs for copy, clone, seek, fallocate, and xattr VFS operations.
- pNFS layout drivers can provide layoutstats private encoders through `devinfo->ld_private.ops->encode()`.

## Risks

XDR length accounting is sensitive: a bad max-size macro or reply-page length can truncate data, overrun a receive buffer, or reject valid replies. `READ_PLUS` segment processing must handle holes, data, out-of-range segments, and EOF consistently. Xattr list decoding must preserve Linux xattr name limits while translating wire-format names that omit the `user.` prefix. Copy and offload decoders must retain protocol-specific details such as server synchronous/consecutive requirements and copy stateids. Any change to argument structures in `nfs42.h` must be mirrored here and in the procedure layer.

## Test/Build Signals

Build coverage requires `CONFIG_NFS_V4_2` and successful compilation against the NFSv4 procedure table. Runtime validation should include packet-level or trace-based confirmation for ALLOCATE/DEALLOCATE/ZERO_RANGE, COPY/COPY_NOTIFY/OFFLOAD_STATUS, READ_PLUS over sparse files, SEEK, CLONE, LAYOUTSTATS/LAYOUTERROR, and all xattr procedures. Boundary tests should cover maximum xattr name/list sizes, oversized server replies, zero-length xattrs, sparse read holes, and `NFS4ERR_*` status translations.
