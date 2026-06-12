# Research: sources/linux/fs/nfsd/nfs4xdr.c

## Purpose

This file implements server-side XDR decode and encode logic for NFSv4 compounds in NFSD. It translates incoming RPC/XDR streams into `struct nfsd4_compoundargs` operation arrays, validates operation numbers against the negotiated NFSv4 minor version, decodes per-operation arguments, and later encodes operation results into the reply stream. It also handles NFSv4 file attribute decode/encode, filehandle/name/string helpers, replay encoding, response size checks, and cleanup of temporary decode allocations.

The file is the hand-written dispatcher and policy layer around the NFSv4 XDR protocol. It delegates some newer generated XDR primitives to `nfs4xdr_gen.h`, but most operation-specific framing, status mapping, resource handling, and integration with NFSD state/VFS/export logic is local.

## Important APIs/Data Structures

- `nfs4svc_decode_compoundargs(struct svc_rqst *rqstp, struct xdr_stream *xdr)`: public decode entry point for the RPC service path. It initializes `struct nfsd4_compoundargs`, clears `RQ_USEDEFERRAL`, and calls `nfsd4_decode_compound`.
- `nfs4svc_encode_compoundres(struct svc_rqst *rqstp, struct xdr_stream *xdr)`: public compound result trailer/header encoder. It writes final compound status, tag, operation count, and calls `nfsd4_sequence_done`.
- `nfsd4_encode_operation(struct nfsd4_compoundres *resp, struct nfsd4_op *op)`: encodes one operation result, including op number, status placeholder, operation-specific result body, response-size validation, stateowner replay capture, status mapping, and release hooks.
- `nfsd4_encode_replay(struct xdr_stream *xdr, struct nfsd4_op *op)`: writes a cached stateowner replay buffer for operations with replay semantics.
- `nfsd4_release_compoundargs(struct svc_rqst *rqstp)`: frees dynamically allocated operation arrays and temporary decode buffers chained through `args->to_free`.
- `nfsd4_encode_fattr_to_buf(...)`: encodes an attribute set into a caller-supplied buffer by setting up a temporary `xdr_stream`.
- `nfsd_suppattrs[3][3]`: supported attribute bitmaps for NFSv4.0, v4.1, and v4.2.
- `nfsd4_dec_ops[]`: operation-number indexed table mapping NFSv4 operations to argument decoders.
- `nfsd4_enc_ops[]`: operation-number indexed table mapping NFSv4 operations to result encoders.
- `nfsd4_enc_fattr4_encode_ops[]`: attribute-number indexed table mapping FATTR4 bits to attribute encoders.
- `struct nfsd4_fattr_args`: local aggregation object passed into attribute encoders. It carries request, filehandle, export, dentry, stat/statfs data, ACLs, security label context, POSIX ACLs, and flags.
- Temporary decode helpers: `svcxdr_tmpalloc`, `svcxdr_dupstr`, and `svcxdr_savemem` preserve variable-length values until compound processing finishes.

## Control Flow

Decode starts in `nfs4svc_decode_compoundargs`. It initializes the argument object, binds the request and XDR stream, disables request deferral for NFSv4 compound decoding, and calls `nfsd4_decode_compound`.

`nfsd4_decode_compound` reads the compound tag, minor version, and client operation count. It caps the operation count at `NFSD_MAX_OPS_PER_COMPOUND`, allocates a larger operation array with `vcalloc` when the inline array is insufficient, and treats unsupported minor versions by setting the effective op count to zero. Each operation number is validated by `nfsd4_opnum_in_range`; legal operations are decoded through `nfsd4_dec_ops[opnum]`, while illegal operations become `OP_ILLEGAL` with `nfserr_op_illegal`. Decode stops after the first operation status error. During the pass it estimates reply reservation requirements, tracks READ/READ_PLUS splice eligibility, and decides whether the duplicate reply cache should cache the compound. Sessions disable this DRC path.

Operation argument decoders use small shared primitives for names, opaque values, times, bitmaps, filehandles, stateids, ACLs, security labels, pNFS structures, copy/offload arguments, and xattrs. `nfsd4_decode_fattr4` is the central writable-attribute decoder used by CREATE, OPEN create paths, and SETATTR. It validates requested writable attribute bitmaps, decodes the encoded attribute list, populates `struct iattr`, decodes NFSv4 ACLs, security labels, umasks, and optionally POSIX ACLs, then verifies the decoded stream length matches `attrlist4_count`.

Encoding is driven one operation at a time by `nfsd4_encode_operation`. The function writes the op number and reserves a status word, skips nontrivial result encoding when a simple error status is enough, calls the encoder from `nfsd4_enc_ops`, commits the stream, checks response size limits, truncates partially encoded results on resource/too-big failures, optionally stores a stateowner replay body, maps status compatibility differences via `nfsd4_map_status`, writes the final status word, and invokes operation release hooks.

Attribute encoding goes through `nfsd4_encode_fattr4`. It copies the requested bitmap, handles migrated/absent filesystems, resolves delegation conflicts for size/change/time attributes, gathers `vfs_getattr` and optionally `vfs_statfs`, composes a temporary filehandle when needed, fetches NFSv4 ACLs, security label context, and POSIX ACLs when requested, then writes the attribute bitmap and a length-prefixed `attr_vals` block. Each set attribute bit calls `nfsd4_enc_fattr4_encode_ops[bit]`. On failure, encoding truncates back to the starting XDR length and releases acquired objects.

Final compound result encoding is completed by `nfs4svc_encode_compoundres`, which fills space reserved earlier in compound processing with the compound status, tag, and encoded operation count.

## Dependencies

This file depends on Linux SUNRPC XDR stream APIs (`xdr_stream_decode_*`, `xdr_inline_decode`, `xdr_reserve_space`, `xdr_commit_encode`, `xdr_truncate_encode`, `write_bytes_to_xdr_buf`, `read_bytes_from_xdr_buf`) and NFSD internal headers for protocol data and execution context: `xdr4.h`, `state.h`, `cache.h`, `netns.h`, `pnfs.h`, `filecache.h`, `vfs.h`, `acl.h`, and `idmap.h`.

It integrates with VFS and kernel helpers through `vfs_getattr`, `vfs_statfs`, dentries/inodes, export filehandles, POSIX ACL APIs, xattr support checks, security label hooks under `CONFIG_NFSD_V4_SECURITY_LABEL`, and pNFS handling under `CONFIG_NFSD_PNFS`.

Generated helpers from `nfs4xdr_gen.h` are used for generated NFSv4.1-derived encoders/decoders such as POSIX ACL enum/permission values, delegation time attributes, ACL model/scope values, and `FATTR4_OPEN_ARGUMENTS`.

## Integration Points

- RPC service layer calls `nfs4svc_decode_compoundargs` and `nfs4svc_encode_compoundres`.
- NFSD compound execution uses decoded `struct nfsd4_op` entries and later calls `nfsd4_encode_operation` per processed operation.
- Duplicate reply cache behavior is influenced by `ntli->ntli_cachetype`, set during compound decode based on whether any decoded operation is cacheable.
- Stateowner replay caching is populated inside `nfsd4_encode_operation` when `resp->cstate.replay_owner` is active.
- Attribute encode/decode paths integrate with CREATE, OPEN, SETATTR, GETATTR, READDIR entry attributes, and standalone buffer encoding via `nfsd4_encode_fattr_to_buf`.
- Feature macros (`CONFIG_NFSD_V4_POSIX_ACLS`, `CONFIG_NFSD_V4_SECURITY_LABEL`, `CONFIG_NFSD_PNFS`) change both supported attributes and operation encoding/decoding behavior.

## Risks

- The operation dispatch tables must remain aligned with protocol operation numbers and minor-version limits. A missing or wrong table entry can misdecode or misencode a valid operation.
- `nfsd4_decode_compound` computes response reservations before execution; incorrect maximum reply estimates can lead to late `nfserr_resource`, `nfserr_rep_too_big`, or truncation paths.
- Temporary decode memory is manually chained through `args->to_free`; any decoded pointer that outlives compound cleanup would become invalid.
- Attribute encoding has many conditional data fetches and bitmap mutations. Bugs can expose unsupported attributes, omit required `rdattr_error`, or leave the XDR stream inconsistent if truncation is missed.
- Security-sensitive conversions occur in ACL, owner/group, and security-label handling. Incorrect name mapping or label length validation can surface protocol or authorization errors.
- Generated helper calls return boolean resource/decode success, while hand-written code returns NFS status values; mapping between these styles must remain consistent.
- Response truncation after partial encoding is expected only for idempotent-safe cases. Non-idempotent operations rely on `warn_on_nonidempotent_op` to catch unsafe late failures.

## Test/Build Signals

- Compile with relevant NFSD feature combinations: base NFSv4, `CONFIG_NFSD_V4_POSIX_ACLS`, `CONFIG_NFSD_V4_SECURITY_LABEL`, and `CONFIG_NFSD_PNFS`.
- Exercise NFSv4.0, v4.1, and v4.2 compounds to validate operation range filtering and supported attribute bitmap selection.
- Run protocol tests for malformed XDR: oversized tags, invalid names, invalid bitmap encodings, invalid enum values from generated helpers, mismatched attribute-list lengths, and unsupported writable attributes.
- Test GETATTR/READDIR attribute combinations for ACLs, POSIX ACLs, security labels, mounted-on fileid, fs_locations, xattrs, delegation-modified attributes, and migrated exports.
- Test response-size/session edge cases that should produce `nfserr_rep_too_big`, `nfserr_rep_too_big_to_cache`, or `nfserr_resource`.
- Validate replay-sensitive operations by retransmitting stateowner operations and confirming `nfsd4_encode_replay` returns the cached encoded result.
