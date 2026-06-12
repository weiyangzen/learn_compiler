# Research: sources/linux/fs/nfs/nfs4state.c

## Purpose

`nfs4state.c` implements the client-side NFSv4 state model: client ID/session establishment, credential selection for state maintenance, open-owner and lock-owner caches, open and lock stateid selection, seqid serialization, lease and state recovery scheduling, migration handling, session reset/binding recovery, and the asynchronous state-manager kthread.

## Important APIs and Data Structures

- Special stateids exported from this file are `zero_stateid`, `invalid_stateid`, and `current_stateid`.
- Client ID APIs include `nfs4_init_clientid()`, `nfs41_init_clientid()`, `nfs4_discover_server_trunking()`, and `nfs41_discover_server_trunking()`.
- Credential APIs include `nfs4_get_machine_cred()`, `nfs4_get_renew_cred()`, and `nfs4_get_clid_cred()`.
- State-owner APIs include `nfs4_get_state_owner()`, `nfs4_put_state_owner()`, `nfs4_purge_state_owners()`, and `nfs4_free_state_owners()`.
- Open-state APIs include `nfs4_get_open_state()`, `nfs4_put_open_state()`, `nfs4_close_state()`, `nfs4_close_sync()`, and `nfs4_state_set_mode_locked()`.
- Lock-state APIs include `nfs4_set_lock_state()`, `nfs4_put_lock_state()`, and `nfs4_free_lock_state()`.
- Stateid selection is performed by `nfs4_select_rw_stateid()`, combining lock, delegation, and open stateids.
- Seqid APIs include `nfs_alloc_seqid()`, `nfs_release_seqid()`, `nfs_free_seqid()`, `nfs_increment_open_seqid()`, `nfs_increment_lock_seqid()`, and `nfs_wait_on_sequence()`.
- Recovery scheduling APIs include exported `nfs4_schedule_lease_recovery()`, `nfs4_schedule_migration_recovery()`, `nfs4_schedule_lease_moved_recovery()`, `nfs4_schedule_stateid_recovery()`, and `nfs4_schedule_session_recovery()`.
- The state manager centers on `nfs4_schedule_state_manager()`, `nfs4_state_manager()`, and `nfs4_run_state_manager()`.

## Control Flow

Client initialization differs by minor version. NFSv4.0 uses `SETCLIENTID` and `SETCLIENTID_CONFIRM`, then sets up renewal. NFSv4.1+ uses `EXCHANGE_ID` and `CREATE_SESSION`, may start reboot reclaim if the exchange was not already confirmed, then marks the client ready. Trunking discovery probes for existing clients and may schedule purge or lease-confirm recovery.

State owners are stored per server in an rb-tree keyed by credentials and cached on an LRU after their reference count reaches zero. Open states are attached both to the inode and to the owner, with list ordering favoring write-capable states during reclaim. Lock states hang off an open state and are referenced through `file_lock_operations` so duplicated and released VFS locks manage NFSv4 lock-state references.

Read/write stateid selection first checks valid open state, then prefers a matching initialized lock stateid, then a delegation stateid, then the open stateid. For servers that support NFSv4.1 stateid semantics, the selected stateid seqid is zeroed.

Seqid serialization queues `struct nfs_seqid` objects on `nfs_seqid_counter::list`; only the first queued seqid may proceed, and release wakes the next RPC task. Open seqids are not incremented when sessions are in use.

Recovery is driven by client state bits. Scheduling functions set bits such as `NFS4CLNT_CHECK_LEASE`, `NFS4CLNT_LEASE_EXPIRED`, `NFS4CLNT_MOVED`, `NFS4CLNT_LEASE_MOVED`, `NFS4CLNT_SESSION_RESET`, or `NFS4CLNT_BIND_CONN_TO_SESSION`, then start the state manager. The state manager loops while work remains, using GFP_NOFS allocation context, draining session slot tables before disruptive operations, and handling tasks in priority order: purge, expired lease, session reset, bind connection, check lease, migration, lease moved, reboot reclaim, expired delegations, and no-grace reclaim.

Reclaim marks state with reboot or no-grace flags, drains slots, reopens files through `recover_open`, reclaims locks through `recover_lock`, handles lost locks, calls pNFS layout recovery, and sends reclaim-complete when needed. Error handling maps protocol failures to more state bits or final errors. Migration fetches `fs_locations`, drains sessions, and replaces transport when a filesystem moves.

## Dependencies

This file depends on SUNRPC clients/tasks, kernel kthreads, workqueues, RCU, rb-trees, spinlocks, refcounts, file locking, credentials, memory reclaim controls, NFSv4 protocol operations from `cl_mvops`, delegation helpers, pNFS layout helpers, idmapping/net namespace data, and tracepoints from `nfs4trace.h`.

## Integration Points

`nfs4renewd.c` feeds lease expiry and renewal into this state manager. `nfs4session.c` supplies session draining, reset, and bind support. Open, close, lock, delegation, pNFS, callback, and XDR paths schedule recovery through the exported functions here. `nfs4super.c` module lifetime indirectly controls this code by registering/unregistering NFSv4 support. Tracepoints `nfs4_state_mgr`, `nfs4_state_mgr_failed`, and lock reclaim events are defined in `nfs4trace.h`.

## Risks

- This is a high-concurrency file: state is shared among RPC tasks, VFS file/lock paths, callback paths, workqueues, and a kthread. Lock ordering across `cl_lock`, owner locks, inode locks, state locks, and file-lock locks is critical.
- Recovery is bit-driven; missing a bit clear/set can cause endless recovery loops, skipped reclaim, or premature client readiness.
- Slot draining can block recovery if a slot is leaked or completion is missed.
- Credential fallback during trunking and client ID setup can change RPC auth flavor before the client is marked ready; mistakes can expose authentication regressions.
- Lost-lock handling intentionally continues in some cases but marks locks lost, which can surface later as I/O errors.
- The state manager sleeps and retries on several protocol errors; incorrect error classification can either spin recovery or fail mounts unnecessarily.

## Test and Build Signals

Build signals include successful NFSv4 compilation with v4.0, v4.1 sessions, and optional v4.2 code. Runtime signals include v4.0 and v4.1 mounts, server reboot recovery, lease expiry recovery, lock reclaim behavior, pNFS layout recovery, delegation recall/expiry, session reset, `BIND_CONN_TO_SESSION`, trunking discovery, migration recovery, and clean unmount. Trace output from `nfs4_state_mgr` and `nfs4_state_mgr_failed` is especially useful for validating state-bit progress.
