# Research: sources/linux/fs/nfsd/xdr4.h

## Purpose
`xdr4.h` is the central server-side NFSv4 XDR and compound-operation type contract. It defines inline XDR encoders, compound state, per-operation request/response structs, the operation union, compound argument/result containers, operation descriptors, and prototypes connecting XDR, state management, and NFSv4 procedure execution.

## Important APIs/Data Structures
- Inline encoders `nfsd4_encode_bool`, `nfsd4_encode_uint32_t`, `nfsd4_encode_uint64_t`, `nfsd4_encode_opaque_fixed`, and `nfsd4_encode_opaque` reserve XDR stream space and return NFS status values.
- `struct nfsd4_compound_state` tracks current and saved file handles, current and saved stateids, session/slot, replay owner, client, minor version, status, and response layout state.
- Per-operation structs cover core NFSv4 operations such as access, close, commit, create, getattr, link, lock, lookup, open, read, readdir, remove, rename, setattr, setclientid, verify, and write.
- NFSv4.1+ structs include exchange-id, sequence, session destruction, reclaim-complete, test/free stateid, directory delegation, pNFS device/layout operations, and secinfo-no-name.
- NFSv4.2 structs include fallocate/deallocate, clone, copy, offload status, copy notify, seek, and xattr operations.
- `struct nfsd4_op` contains the opcode, status, descriptor, replay pointer, and a large `union nfsd4_op_u` for operation-specific payloads.
- `struct nfsd4_compoundargs` and `struct nfsd4_compoundres` are decode/encode containers for compound RPCs.
- `enum nfsd4_op_flags` and `struct nfsd4_operation` define dispatch metadata, release hooks, response-size prediction, and stateid get/set hooks.

## Control Flow
The NFSv4 RPC layer decodes a compound into `nfsd4_compoundargs`, placing each operation in `nfsd4_op`. Compound execution advances through the op array while `nfsd4_compound_state` carries current file handle, saved file handle, session slot, and stateid context. Each operation descriptor invokes an `op_func`, optional release hook, optional response-size estimator, and optional stateid hooks. Encoding writes operation results with `nfs4svc_encode_compoundres`, `nfsd4_encode_operation`, or replay-specific encoding.

## Dependencies
The header includes `state.h` and `nfsd.h`. It depends on NFSv4 protocol constants, `struct svc_rqst`, `struct xdr_stream`, `struct svc_fh`, `struct svc_export`, `struct nfsd_file`, state owner/client/session/slot types, pNFS layout structures, callback structures, `struct xdr_netobj`, `struct xdr_buf`, `struct iattr`, POSIX ACL types, and file-handle types.

## Integration Points
- `nfs4xdr.c` implements the decode/encode prototypes and uses the inline encoders.
- `nfs4state.c`, callback code, and session code implement many state-management prototypes declared here.
- `vfs.c` consumes NFSv4 structs for clone, copy, fallocate, xattr, and compound-state helper interactions.
- `trace.h` references many of these types for compound, stateid, session, callback, copy, and pNFS tracepoints.
- `xdr4cb.h` sizes callback request and response buffers for the callback structures declared or referenced here.

## Risks
- The operation union is a broad ABI inside nfsd; field changes must stay synchronized with decode, execute, encode, trace, and release code.
- Response-size estimators and `op_flags` protect duplicate reply cache and non-idempotent operations; incorrect flags can produce replay or compound semantics bugs.
- Session and stateid fields in `nfsd4_compound_state` are shared across operations, so stale flags or mishandled current/saved stateids can corrupt later operations in the same compound.
- Inline XDR encoders must check `xdr_reserve_space` results and maintain padding; mistakes cause malformed replies or buffer overruns.
- NFSv4.2 COPY/offload structs combine async lifetime, callbacks, stateids, and file references, making ownership and release discipline important.

## Test/Build Signals
- Build coverage requires `CONFIG_NFSD_V4` and should include NFSv4.0, v4.1 sessions, pNFS, and v4.2 features where available.
- Runtime validation should cover multi-operation compounds, PUTFH/SAVEFH state transitions, OPEN/CLOSE/LOCK stateids, sessions and replay, READ/WRITE/COMMIT, CREATE/REMOVE/RENAME/LINK, xattrs, CLONE/COPY/offload, SEEK, and pNFS layout/device operations.
- XDR boundary tests with small reply buffers are important because many helpers return `nfserr_resource`.
