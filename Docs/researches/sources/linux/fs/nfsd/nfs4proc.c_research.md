# Research: sources/linux/fs/nfsd/nfs4proc.c

## Purpose
`nfs4proc.c` is the central NFSD NFSv4 procedure implementation. It executes NFSv4 COMPOUND operations, dispatches each operation through an operation descriptor table, manages current and saved filehandles/stateids, bridges protocol operations to NFSD VFS and state helpers, implements NFSv4.1 session ordering rules, and includes NFSv4.2 features such as COPY, CLONE, ALLOCATE, DEALLOCATE, SEEK, READ_PLUS, and xattrs.

## Important APIs and Data Structures
- `struct nfsd4_operation nfsd4_ops[]` maps every NFSv4 op number to its executor, optional release hook, op flags, name, reply-size estimator, and current-stateid get/set hooks.
- `nfsd4_proc_compound()` is the COMPOUND executor and the main control loop for decoded NFSv4 operations.
- `struct nfsd4_compound_state` holds mutable per-compound state such as current filehandle, saved filehandle, current stateid, client/session context, replay owner, and special permission state.
- `set_change_info()` populates NFSv4 `change_info4` replies from pre/post attributes saved in `svc_fh`.
- OPEN helpers include `nfsd4_create_file()`, `do_open_lookup()`, `do_open_fhandle()`, and `nfsd4_open()`.
- COPY/offload helpers include `nfsd4_copy`, `nfsd4_do_async_copy()`, `nfsd4_send_cb_offload()`, `nfsd4_offload_status()`, `nfsd4_offload_cancel()`, and `nfsd4_copy_notify()`.
- pNFS helpers under `CONFIG_NFSD_PNFS` include `nfsd4_getdeviceinfo()`, `nfsd4_layoutget()`, `nfsd4_layoutcommit()`, and `nfsd4_layoutreturn()`.

## Control Flow
- RPC procedure dispatch enters through `nfsd_procedures4[]`: NULL calls use `nfsd4_proc_null()`, and COMPOUND calls decode with `nfs4svc_decode_compoundargs()`, execute `nfsd4_proc_compound()`, then encode with `nfs4svc_encode_compoundres()`.
- `nfsd4_proc_compound()` reserves reply header space, initializes compound state filehandles, disables request deferral, validates the minor version, checks NFSv4.1 operation ordering, optionally marks stale source filehandles for inter-server copy, then iterates decoded operations.
- For each op, the loop handles decoder-preloaded errors, filehandle presence, migrated filesystem restrictions, reply-size preflight for non-idempotent operations, current-stateid injection, operation execution, replay-cache handling, stateid update/clear hooks, wrongsec checks, response encoding, stats accounting, and replay cleanup.
- OPEN processing validates create/claim combinations, handles session reclaim completion requirements, processes owner seqids and replay, validates create attributes, enforces grace/no-grace rules, performs lookup or create, checks permissions, calls state-layer open processing, and installs the resulting filehandle in compound state.
- READ and WRITE validate offsets and stateids through `nfs4_preprocess_stateid_op()`, acquire `nfsd_file` references, call VFS helpers, manage zero-copy/splice restrictions, and release files through op release hooks.
- NFSv4.2 COPY verifies source and destination stateids for intra-server copy or optionally sets up inter-server copy. Synchronous copy runs in the request context; asynchronous copy allocates copy state, starts a kthread, records it on the client async list, and later sends `CB_OFFLOAD`.
- pNFS operations validate export layout capability, device ID maps, layout stateids, io modes, length ranges, grace rules, and delegate actual layout-specific work to `nfsd4_layout_ops`.
- Reply-size helpers compute conservative maximum response sizes before executing operations that modify state, preventing execution when a successful reply cannot be encoded.

## Dependencies
- NFSD VFS layer through helpers such as `nfsd_lookup()`, `nfsd_create()`, `nfsd_setattr()`, `nfsd_vfs_write()`, `nfsd_commit()`, xattr helpers, fallocate helpers, and file-cache acquisition.
- NFSD state layer for opens, locks, delegations, sessions, client tracking, stateid preprocessing, copy-notify state, replay handling, and current-stateid management.
- XDR4 encode/decode layer for operation arguments, responses, replay encoding, attribute encoding, and compound release.
- Optional pNFS common code from `nfs4layouts.c` and layout drivers through `pnfs.h`.
- Optional inter-server server-side copy support under `CONFIG_NFSD_V4_2_INTER_SSC`, including NFS client-side mount/open helpers.

## Integration Points
- `nfsd_version4` exposes NFSD NFS version 4 to the SUNRPC server core and points dispatch at `nfsd_dispatch`.
- `nfs4callback.c` is used for asynchronous COPY completion callbacks via `nfsd4_init_cb()`, `nfsd41_cb_referring_call()`, and `nfsd4_try_run_cb()`.
- `nfs4layouts.c` provides layout state and return/insert/device helpers consumed by the pNFS operation implementations in this file.
- `nfs4idmap.c` participates indirectly through attribute encode/decode paths used by GETATTR, SETATTR, CREATE, OPEN create, VERIFY, and NVERIFY.
- Export, security, and wrongsec handling integrate through filehandle verification, `check_nfsd_access()`, SECINFO operations, and operation flags in `nfsd4_ops[]`.

## Risks
- COMPOUND execution is sensitive to operation flags. Incorrect `ALLOWED_WITHOUT_FH`, `OP_MODIFIES_SOMETHING`, `OP_CACHEME`, `OP_CLEAR_STATEID`, or wrongsec flags can cause protocol-visible regressions.
- Reply-size estimation must be conservative for non-idempotent operations; underestimation can execute state-changing operations without enough reply space.
- OPEN create paths mutate umask, attributes, ACL ownership, verifier timestamps, filehandles, and replay state, so error paths must restore state and release references exactly once.
- Async COPY spans request state, kthreads, client references, file references, callback state, and reaper cleanup. Races with client shutdown, offload cancel, and superblock cancellation are high-risk.
- Inter-server copy mounts remote NFS exports and has explicit stale-filehandle bypass logic; this must remain limited to valid COPY source filehandles.
- Grace-period gates on open, lock, layoutcommit, remove, rename, xattr mutation, and reclaim operations are protocol-critical.

## Test and Build Signals
- Core build coverage requires NFSD NFSv4. Optional sections require `CONFIG_NFSD_PNFS` and `CONFIG_NFSD_V4_2_INTER_SSC`.
- Runtime tracepoints include compound start/status, read/write start/done, copy start/done, async copy, callback offload, layout lookup failures, and VFS getattr/readdir.
- Tests should include compound ordering for NFSv4.1, replay handling for NFSv4.0 OPEN, current-stateid propagation, wrongsec after putfh-like operations, and reply-size handling for modifying operations.
- Feature tests should cover OPEN create modes, READ/WRITE bounds, COPY sync and async, OFFLOAD_STATUS/CANCEL, COPY_NOTIFY, CLONE, ALLOCATE/DEALLOCATE, SEEK, xattrs, pNFS layout operations, and grace-period behavior.
