# Research: sources/linux/fs/nfs/nfs4trace.h

## Purpose

`nfs4trace.h` defines the Linux tracepoint catalog for the NFSv4 client. It covers client ID/session operations, callback sequence handling, state-manager progress, XDR errors, open/close/lock operations, delegation and stateid checks, namespace operations, inode operations, idmapping, read/write/commit I/O, pNFS layout and device activity, flexfiles and block layout errors, sparse/copy/clone/offload operations, and xattrs.

## Important APIs and Data Structures

- `TRACE_SYSTEM nfs4` names the trace subsystem.
- `DECLARE_EVENT_CLASS` plus `DEFINE_EVENT` families reduce repeated tracepoint definitions for client IDs, XDR status, opens, locks, delegations, lookups, inode operations, stateid operations, idmapping, I/O, pNFS layout/device operations, block PR-key operations, sparse operations, offload status, and xattrs.
- Helper display macros include `show_nfs_fattr_flags()`, `show_nfs4_clp_state()`, `show_nfs4_state_flags()`, `show_nfs4_lock_flags()`, `show_delegation_flags()`, `show_stateid_type()`, `show_pnfs_update_layout_reason()`, `show_pr_status()`, and `show_llseek_mode()`.
- `TRACE_DEFINE_ENUM()` entries register client-state, open-state, pNFS layout reason, PR status, and sparse content constants for readable trace output.
- Trace payloads frequently capture compact identifiers such as NFS filehandle hashes, stateid hashes, session ID hashes, device major/minor numbers, file IDs, XIDs, task IDs, slot IDs, sequence IDs, and protocol status values.

## Control Flow

The header follows the kernel tracepoint pattern. Normal include sites see declarations guarded by `_TRACE_NFS4_H`; the `nfs4trace.c` include with `CREATE_TRACE_POINTS` emits the definitions. The final `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `<trace/define_trace.h>` inclusion allow the trace generator to find this header.

At runtime, each `trace_nfs4_*` call in NFSv4 code fills a statically defined payload in `TP_fast_assign()` and formats it through `TP_printk()`. Most event classes normalize negative Linux/NFS errors into positive stored `error` fields and print them back as negative status with `show_nfs4_status()`.

## Dependencies

The header depends on Linux tracepoint infrastructure, shared SUNRPC trace helpers, filesystem/NFS trace helpers, and NFS delegation declarations. Many tracepoint prototypes refer to structures defined elsewhere in the NFS client, such as `nfs_client`, `nfs4_session`, `nfs4_sequence_args`, `nfs4_state`, `nfs_open_context`, `nfs_fattr`, pNFS layout headers, device IDs, lock state, copy/offload arguments, and xattr arguments.

## Integration Points

`nfs4state.c` uses the state-manager and lock-reclaim tracepoints. Session setup and SEQUENCE paths use session/slot tracepoints. Open, close, lock, delegation, XDR, idmapping, pNFS, sparse-file, server-side-copy, clone, offload, and xattr code across the NFSv4 client emit the rest. `nfs4trace.c` instantiates this header and exports a subset of tracepoints for loadable pNFS layout modules.

## Risks

- Tracepoint prototypes are part of an in-kernel observability ABI; changing argument types requires updating every emitter and any modules using exported tracepoints.
- `TP_fast_assign()` blocks dereference many nested pointers; emitters must only call tracepoints when the referenced objects are valid.
- Hashes of filehandles, stateids, and session IDs are useful for correlation but not globally unique.
- Formatting macros must stay synchronized with enum/bit definitions in the NFS client; stale mappings produce misleading traces.
- This large header is compiled in special trace-generation contexts, so include dependencies and forward declarations must be kept minimal but sufficient.

## Test and Build Signals

Build signals include successful tracepoint generation from `nfs4trace.c` and successful compilation of all callers of generated `trace_nfs4_*` helpers. Runtime signals include readable events under the `nfs4` trace system, correct decoding of NFSv4 status values and state flags, and exported pNFS tracepoints resolving for loadable modules.
