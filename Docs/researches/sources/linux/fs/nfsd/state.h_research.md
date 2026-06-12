# Research: sources/linux/fs/nfsd/state.h

## Purpose
`state.h` defines the core NFSv4 server state model: clientids, stateids, sessions, callbacks, delegations, open/lock owners, replay buffers, per-file state, pNFS layout state, blocked locks, and exported state-management APIs.

## Important APIs/Data Structures
- Identity types: `clientid_t`, `stateid_opaque_t`, `stateid_t`, and `copy_stateid_t`.
- Callback objects: `struct nfsd4_callback`, `struct nfsd4_callback_ops`, referring call lists, callback connection/security/session fields.
- Common stateid object: `struct nfs4_stid` with type/status bits, refcount, owning client/file, lock, and free hook.
- Delegation state: `struct nfs4_delegation`, delegation helpers `deleg_is_read`, `deleg_is_write`, and delegated attribute callback data in `struct nfs4_cb_fattr`.
- Sessions: `struct nfsd4_session`, slots, channel attributes, connections, and create-session cache.
- Client state: `struct nfs4_client` with id/name hashes, stateid idr, openowners, delegations, sessions, callbacks, reclaim flags, client debugfs object, async copy state, and optional pNFS/SCSI state.
- Owner/file/stateid structs: `nfs4_stateowner`, `nfs4_openowner`, `nfs4_lockowner`, `nfs4_file`, `nfs4_ol_stateid`, and `nfs4_layout_stateid`.
- Public APIs cover stateid lookup/preprocessing, callback scheduling, copy notify state, client put/reclaim/tracking, copy shutdown, delegation conflict checks, blocked locks, and grace-period control.

## Control Flow
NFSv4 request processing uses client/session lookup to identify a `nfs4_client`, then stateid preprocessing resolves an incoming `stateid_t` to a typed `nfs4_stid`. Open and lock operations create `nfs4_ol_stateid` objects tied to stateowners and files; delegation operations create `nfs4_delegation` objects with callbacks; pNFS operations use `nfs4_layout_stateid`.

Session processing uses slots to enforce sequence IDs and replay cache limits. Callback work items invoke operation-specific `nfsd4_callback_ops`, track sequence status, and can include referring-call lists for v4.1 callback sequencing.

The laundromat/recovery path uses client timestamps, reclaim records, courtesy-client states, and grace-period helpers to expire or preserve client state. Copy offload state is explicitly time-limited to avoid accumulating unreleased async copy state.

## Dependencies
- Crypto MD5 for recovery directory naming, IDR/XArray/list/refcount/spinlock/mutex/workqueue primitives, SUNRPC transport/client/callback infrastructure, and NFS protocol structs.
- NFSD filehandle definitions from `nfsfh.h` and service declarations from `nfsd.h`.
- pNFS portions depend on `CONFIG_NFSD_PNFS` and backend support.

## Integration Points
- NFSv4 operation implementation files consume nearly every struct and API in this header.
- `nfsctl.c` uses client debugfs helpers and grace-ending APIs.
- `nfssvc.c` starts/stops v4 state and callback net state through declarations in `nfsd.h` and this state model.
- `pnfs.h` uses `nfs4_client`, `nfs4_file`, and `nfs4_layout_stateid`.

## Risks
- Refcount and lifetime rules are complex: clients can have resting refcount zero, stateids can remain for replay, delegations can be held by callbacks and active threads, and sessions are active-use refcounted.
- Multiple locks protect different fields (`client_lock`, `cl_lock`, `sc_lock`, `st_mutex`, `ls_lock`, `fi_lock`, async locks); wrong lock choice can corrupt state.
- Sequence/replay state must be exact for NFSv4 correctness.
- Courtesy-client expiration and delegation recall interact with client-visible lock/share guarantees.
- Feature-guarded fields must stay aligned with code that assumes pNFS, SCSI layout, inter-SSC copy, or callback support.

## Test/Build Signals
- Build matrix should include NFSv4.0, v4.1 sessions, v4.2 copy/offload, pNFS, SCSI layout, and configurations without those options.
- Runtime validation should cover open/close replay, lock sequencing, delegation recall/revoke/free, client recovery/grace, session slot replay, callback path transitions, async copy cleanup, and pNFS layout recall.
- Lockdep, KASAN, refcount debugging, and stress tests with client disconnect/reconnect are high-value signals.
