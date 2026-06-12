# Research: sources/linux/fs/nfs/nfs4xdr.c

## Purpose

`nfs4xdr.c` is the Linux NFS client-side XDR implementation for NFSv4 compound RPCs. It converts in-kernel NFS operation argument structures into NFSv4 wire-format COMPOUND calls, decodes server replies back into result structures, and publishes the NFSv4 RPC procedure table consumed by the SUNRPC client layer. The file covers NFSv4.0, NFSv4.1 session and pNFS operations, and conditionally includes NFSv4.2 XDR support through `nfs42xdr.c`.

## Important APIs and Data Structures

- `struct compound_hdr` tracks the currently encoded or decoded COMPOUND: status, operation count, tag metadata, expected reply length, and minor version.
- The many `*_maxsz` and `NFS4_enc_*_sz` / `NFS4_dec_*_sz` macros define per-operation XDR buffer sizing. They are used in `nfs4_procedures[]` as `.p_arglen` and `.p_replen`.
- Exported overhead constants `nfs41_maxwrite_overhead`, `nfs41_maxread_overhead`, and `nfs41_maxgetdevinfo_overhead` describe RPC/XDR overhead for NFSv4.1 I/O and device-info paths. `nfs41_maxgetdevinfo_overhead` is exported with `EXPORT_SYMBOL_GPL`.
- Low-level encode helpers include `reserve_space()`, `encode_string()`, `encode_uint32()`, `encode_uint64()`, `xdr_encode_bitmap4()`, `mask_bitmap4()`, `encode_compound_hdr()`, `encode_op_hdr()`, `encode_nops()`, `encode_nfs4_stateid()`, and `encode_attrs()`.
- Low-level decode helpers include `decode_compound_hdr()`, `__decode_op_hdr()`, `decode_op_hdr()`, `decode_bitmap4()`, `decode_attr_bitmap()`, `decode_attr_length()`, `verify_attr_len()`, and a long family of `decode_attr_*()` helpers.
- Per-operation encoders are named `nfs4_xdr_enc_*()` and build COMPOUND sequences for operations such as read, write, open, close, setattr, lookup, readdir, fsinfo, state/session operations, security information, pNFS layout operations, and stateid management.
- Per-operation decoders are named `nfs4_xdr_dec_*()` and mirror the encoders, checking the COMPOUND header, decoding `SEQUENCE` where applicable, then decoding each expected operation result in order.
- `int nfs4_decode_dirent(struct xdr_stream *xdr, struct nfs_entry *entry, bool plus)` is a visible helper used when cached NFSv4 READDIR data is later consumed by directory iteration.
- `const struct rpc_procinfo nfs4_procedures[]` maps each `NFSPROC4_CLNT_*` procedure index to encoder, decoder, argument size, reply size, statistics index, and procedure name.
- `const struct rpc_version nfs_version4` publishes version number 4, the procedure table, and per-procedure call counters.

## Control Flow

Encoding generally follows a fixed COMPOUND pattern. A top-level `nfs4_xdr_enc_*()` function initializes `struct compound_hdr`, chooses the minor version from `nfs4_xdr_minorversion()` or from the client/session object, writes the COMPOUND header, appends operations with helpers such as `encode_sequence()`, `encode_putfh()`, and the operation-specific encoder, prepares reply pages when bulk data is expected, and finishes by patching the operation count with `encode_nops()`.

Decoding follows the inverse structure. A top-level `nfs4_xdr_dec_*()` function reads the COMPOUND header with `decode_compound_hdr()`, consumes expected operation headers via `decode_op_hdr()` or lower-level helpers, decodes state/session metadata and operation results, populates the caller's result structure, and returns Linux error codes translated from NFSv4 status values when an operation reports failure.

Attribute decoding is table-like but implemented procedurally. `decode_getfattr_attrs()` consumes an attribute bitmap and length, then calls specific `decode_attr_*()` helpers in protocol order. Each helper validates that earlier attributes are not unexpectedly still set, consumes XDR data only when the corresponding bitmap bit is present, clears the bit after successful consumption, and contributes validity flags such as `NFS_ATTR_FATTR_SIZE`, `NFS_ATTR_FATTR_MODE`, or `NFS_ATTR_FATTR_V4_LOCATIONS`.

Bulk read-like paths use SUNRPC page plumbing. READ, READDIR, READLINK, GETACL, FS_LOCATIONS, GETDEVICEINFO, and LAYOUTGET call `rpc_prepare_reply_pages()` with the expected fixed reply prefix. WRITE marks `req->rq_snd_buf.flags` with `XDRBUF_WRITE`, and READ marks `req->rq_rcv_buf.flags` with `XDRBUF_READ`.

The file ends by conditionally including `nfs42xdr.c` under `CONFIG_NFS_V4_2`, then building `nfs4_procedures[]` with `PROC`, `PROC40`, `PROC41`, `PROC42`, and `STUB` macros. Disabled protocol versions keep procedure slots as named stubs so table indexes remain stable.

## Dependencies

- Kernel XDR and SUNRPC APIs: `struct xdr_stream`, `struct rpc_rqst`, `struct rpc_procinfo`, `struct rpc_version`, `xdr_stream_encode_*()`, `xdr_stream_decode_*()`, `xdr_inline_decode()`, `rpc_prepare_reply_pages()`, and RPC buffer flags.
- NFS protocol headers: `<linux/nfs.h>`, `<linux/nfs4.h>`, `<linux/nfs_fs.h>`, and `<linux/nfs_common.h>` provide protocol constants, attribute bits, status codes, stateid sizes, and common structures.
- Local NFS client headers: `nfs4_fs.h`, `internal.h`, `nfs4idmap.h`, `nfs4session.h`, `pnfs.h`, and `netns.h` provide NFSv4 client structures, session slots, pNFS layout/device structures, id mapping, and internal helpers.
- Trace integration comes from `nfs4trace.h`, including status and bad-operation/filehandle tracepoints.
- Conditional features are controlled by `CONFIG_NFS_V4_0`, `CONFIG_NFS_V4_2`, and `CONFIG_NFS_V4_SECURITY_LABEL`.
- ID mapping helpers such as `nfs_map_uid_to_name()`, `nfs_map_group_to_gid()`, and related calls are used when encoding or decoding owner and group attributes.

## Integration Points

- `nfs_version4` and `nfs4_procedures[]` are the main integration surface with the SUNRPC client. Other NFS client code selects a procedure index, and the RPC layer invokes the registered XDR callbacks.
- The argument and result structures accepted by the encoders/decoders are owned by the broader NFS client implementation: examples include `struct nfs_pgio_args`, `struct nfs_pgio_res`, `struct nfs_openargs`, `struct nfs_openres`, `struct nfs4_layoutget_args`, and `struct nfs41_create_session_args`.
- Session-aware operations integrate with `struct nfs4_sequence_args`, `struct nfs4_session`, and the session slot table to derive minor version and encode/decode `SEQUENCE`.
- pNFS integration includes GETDEVICEINFO, LAYOUTGET, LAYOUTCOMMIT, LAYOUTRETURN, layout stateids, device pages, and layout payload pages.
- Directory caching integrates through `nfs4_decode_dirent()`, which decodes cached READDIR entries when VFS directory iteration calls back into the NFS client.
- Security and migration paths integrate via SECINFO, SECINFO_NO_NAME, FS_LOCATIONS, security labels, ACL attributes, and callback/session establishment procedures.

## Risks

- XDR size macros must stay synchronized with the actual encode/decode logic. Underestimating `.p_arglen`, `.p_replen`, or fixed reply prefixes can corrupt request construction or page placement.
- COMPOUND operation ordering is strict. Adding, removing, or reordering encode operations requires matching decoder changes and expected reply-length accounting.
- Attribute bitmap handling is fragile because each `decode_attr_*()` helper assumes protocol-order consumption and clears bits as it goes. A missed bit clear or out-of-order decode can desynchronize the stream.
- Server-controlled lengths are frequent: file handles, opaque strings, ACLs, FS_LOCATIONS paths, security labels, layout data, and directory entries all require bounds enforcement. The file contains many checks, but changes in these areas carry memory-safety and protocol-compliance risk.
- Minor-version behavior is mixed in one file. NFSv4.0 clientid operations, NFSv4.1 session operations, pNFS, and NFSv4.2 procedures share helper infrastructure but have different protocol requirements.
- Bulk data paths depend on exact `rpc_prepare_reply_pages()` offsets and `hdr.replen` accounting. Errors can surface as truncated reads, malformed directory listings, or layout/device decode failures.
- ID mapping fallback behavior can silently map unknown owners/groups to nobody-like values or leave attributes unset, which matters for permission semantics.

## Test and Build Signals

- A kernel build with NFS client support should compile this file and catch type or configuration-gated symbol errors. Important build variants include NFSv4.0 enabled/disabled, NFSv4.2 enabled/disabled, pNFS-enabled configurations, and security-label support.
- Link-time signals include successful resolution of `nfs_version4`, `nfs4_procedures[]`, `nfs4_decode_dirent()`, and the exported `nfs41_maxgetdevinfo_overhead`.
- Runtime smoke tests should mount NFSv4 exports and exercise LOOKUP, GETATTR, READ, WRITE, COMMIT, READDIR, OPEN/CLOSE, LOCK/LOCKU, ACL, and symlink paths.
- NFSv4.1-specific tests should cover session establishment, `SEQUENCE`, lease-time retrieval, reclaim-complete, pNFS layout operations where available, and device-info reply page handling.
- Tracepoints from `nfs4trace.h` and NFS XDR debug output are useful failure signals for bad operation numbers, NFS status translations, and malformed file handles.
