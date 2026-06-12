# Research: sources/linux/fs/nfsd/nfs4state.c

## Purpose

`nfs4state.c` is the main NFSv4 server state engine for knfsd. It owns the lifetime and validation of NFSv4 client records, NFSv4.1 sessions, replay slots, open and lock owners, open/lock/delegation stateids, copy-notify stateids, courtesy clients, delegation recall, reclaim/grace behavior, and state cleanup during server shutdown. It also exposes operation handlers used by the NFSv4 compound processor for client/session establishment, sequencing, open confirmation and downgrade, close, lock/lockt/locku, delegreturn, free/test stateid, renew, and stateid current-stateid propagation.

The file is not just a protocol dispatcher. It is the concurrency boundary between NFSv4 protocol state, Linux VFS files, POSIX locks, file leases used as delegations, callback RPC work, namespace-level laundromat cleanup, memory shrinkers, nfsdfs client control files, and reboot recovery tracking.

## Important APIs and Data Structures

Important exported or cross-file entry points include:

- `nfsd4_create_laundry_wq()` / `nfsd4_destroy_laundry_wq()` for the global `nfsd4` workqueue used by laundromat and shrinker cleanup.
- `nfsd4_exchange_id()`, `nfsd4_create_session()`, `nfsd4_sequence()`, `nfsd4_sequence_done()`, `nfsd4_destroy_session()`, `nfsd4_bind_conn_to_session()`, and `nfsd4_backchannel_ctl()` for NFSv4.1+ client/session setup, slot replay handling, and backchannel management.
- `nfsd4_process_open2()`, `nfsd4_cleanup_open_state()`, `nfsd4_open_confirm()`, `nfsd4_open_downgrade()`, `nfsd4_close()`, and `nfsd4_renew()` for open-owner and open-state transitions.
- `nfsd4_lock()`, `nfsd4_lockt()`, `nfsd4_locku()`, `nfsd4_release_lockowner()`, `nfsd4_lock_release()`, and `nfsd4_lockt_release()` for POSIX byte-range lock state.
- `nfs4_preprocess_stateid_op()`, `nfsd4_lookup_stateid()`, `nfsd4_test_stateid()`, and `nfsd4_free_stateid()` for generic stateid lookup and validation.
- `nfsd4_deleg_getattr_conflict()`, `nfsd_get_dir_deleg()`, `nfsd_update_cmtime_attr()`, and `nfsd_wait_for_delegreturn()` for delegation conflict handling and delegated timestamp support.
- `nfs4_state_start()`, `nfs4_state_shutdown()`, `nfs4_state_start_net()`, `nfs4_state_shutdown_net()`, `nfsd4_init_slabs()`, `nfsd4_free_slabs()`, and `nfsd4_init_leases_net()` for global and per-netns lifecycle.
- `nfs4_client_to_reclaim()`, `nfs4_has_reclaimed_state()`, `nfs4_remove_reclaim_record()`, `nfs4_release_reclaim()`, `nfsd4_find_reclaim_client()`, and `nfs4_check_open_reclaim()` for reboot recovery records.
- `nfsd4_set_*stateid()` and `nfsd4_get_*stateid()` helpers for NFSv4.1 current-stateid substitution.

Core data structures are allocated from dedicated slabs: `nfs4_client`, `nfs4_openowner`, `nfs4_lockowner`, `nfs4_file`, `nfs4_ol_stateid`, `nfs4_delegation`, and `nfs4_clnt_odstate`. Stateids are keyed through a per-client IDR (`cl_stateids`), while server-to-server copy stateids use `nn->s2s_cp_stateids`.

State identity has several special forms: `zero_stateid`, `one_stateid`, `currentstateid`, and `close_stateid`, with macros `ZERO_STATEID`, `ONE_STATEID`, `CURRENT_STATEID`, and `CLOSE_STATEID`. Regular stateids carry `si_opaque.so_clid`, `si_opaque.so_id`, a type such as `SC_TYPE_OPEN`, `SC_TYPE_LOCK`, or `SC_TYPE_DELEG`, status bits such as `SC_STATUS_CLOSED`, `SC_STATUS_REVOKED`, `SC_STATUS_ADMIN_REVOKED`, and a generation number advanced by `nfs4_inc_and_copy_stateid()`.

The principal indexes are:

- Per-netns confirmed/unconfirmed client ID hash tables, confirmed/unconfirmed client name rbtrees, session ID hash table, client LRU, close LRU, delegation recall LRU, blocked-lock LRU, and copy-state IDR.
- Per-client owner hash table (`cl_ownerstr_hashtbl`), openowner list, delegation list, revoked delegation list, session list, async copy list, and callback workqueue.
- Global `nfs4_file_rhltable`, keyed by inode while comparing exact filehandles, with alias tracking for multiple filehandles referring to the same inode.
- Per-file lists for open/lock stateids, delegations, per-client open/delegation counters, cached `nfsd_file` handles by access mode, share deny bitmap, and delegation files.

## Control Flow

Client establishment starts with `nfsd4_exchange_id()`. It builds a new client record, checks exchange flags and security policy, compares existing confirmed/unconfirmed records by client owner name, handles RFC case distinctions for verifier and credential matches, and either returns an existing confirmed clientid or installs a new unconfirmed client. `nfsd4_create_session()` then validates channel attributes, consumes or replays the client create-session slot, confirms an unconfirmed client when appropriate, creates a session, hashes it under the session table and client list, binds the transport connection, probes the callback path, and caches the create-session result.

Each NFSv4.1+ compound begins with `nfsd4_sequence()`. It finds and references the session, checks request size, operation count, slot ID, and slot seqid, handles replay-cache responses for duplicate requests, binds an unbound connection when allowed, restricts the response buffer according to `cachethis`, marks the slot in use, and optionally grows the slot table when the client reaches the current maximum. `nfsd4_sequence_done()` stores the reply cache entry, clears `NFSD4_SLOT_INUSE`, and drops the session reference. A global shrinker and per-session target slot count allow slot tables to shrink under memory pressure.

Open processing is split across prior decode/preprocessing and `nfsd4_process_open2()`. The function inserts or looks up the `nfs4_file`, checks delegation state if the file already exists, finds an existing open stateid or initializes a new one, then either upgrades existing access or acquires the VFS file with the requested share access. It records per-client open/delegation state, increments and returns the stateid, and may grant a read/write delegation through `nfs4_open_delegation()`. Delegation setup acquires or reuses a delegation `nfsd_file`, creates a delegation stateid, sets a Linux lease with `kernel_setlease()`, verifies the dentry and conflict conditions again after the lease is installed, hashes the delegation under file/client lists, and returns delegation metadata in the OPEN response. On failures, OPEN can still succeed without a delegation.

Close and downgrade are seqid-mutating operations. `nfsd4_open_downgrade()` validates the open stateid, ensures requested access and deny modes are subsets of existing bitmaps, releases dropped access bits, recomputes aggregate deny mode, bumps the stateid generation, and advances replay seqid. `nfsd4_close()` validates the open stateid, marks it closed, increments generation for racing users, unhashes it, and either frees it immediately for v4.1+ or moves v4.0 state to the close LRU so CLOSE replay remains possible for one lease interval.

Lock processing has two paths. A new lock validates the open stateid and openowner seqid, finds or creates a lockowner and lock stateid, then calls the VFS lock manager via `vfs_lock_file()`. Existing lock operations validate the lock stateid directly. Blocking locks may enqueue `nfsd4_blocked_lock` records and use callback notify-lock operations. `nfsd4_lockt()` tests conflicts with a temporary server-side open, and `nfsd4_locku()` creates an unlock `file_lock` and submits it to the VFS. `nfsd4_release_lockowner()` refuses release when POSIX locks still exist for that owner, otherwise unhashes lock stateids and clears pending blockers.

Stateid validation is centralized. `nfs4_preprocess_stateid_op()` handles all-zero/all-one special stateids for IO, looks up normal open/lock/delegation stateids, falls back to copy-notify stateid lookup for inter-server copy, checks generation numbers, validates open/delegation access modes, verifies the current filehandle, and optionally returns an `nfsd_file`. `nfs4_preprocess_seqid_op()` additionally assigns the replay owner, locks the `nfs4_ol_stateid`, checks seqids, and leaves the stateid mutex held for mutation.

The laundromat is the periodic cleanup engine. `nfs4_laundromat()` ends the grace period when allowed, expires copy-notify records, reaps async copies, transitions inactive clients to courtesy state, expires clients when their lease is exhausted or when client limits require trimming, cleans old v4.0 admin-revoked stateids, revokes recalled delegations that were not returned within a lease interval, drops v4.0 close replay state from the close LRU, expires stale blocked lock notifications, services delayed inter-server-copy unmounts when enabled, and triggers delegation recall-any when the delegation limit is reached. `nfsd4_state_shrinker_worker()` reaps courtesy clients and recalls delegations under memory pressure.

Startup and shutdown are layered. Global startup initializes the file rhltable, session-slot shrinker, and delegation limit. Per-net startup allocates client/session tables, initializes locks/lists/IDRs/work items, starts lock grace, initializes client tracking, and schedules the laundromat. Shutdown disables work, ends grace, destroys recalled delegations, exits client tracking, expires all clients, checks blocked lock cleanup, frees tables, destroys the rhltable, and frees shrinkers.

## Dependencies

Kernel dependencies include VFS files, dentries, inodes, path lookup, `file_lock` and lease APIs, `notify_change()`, fsnotify, memory reclaim shrinkers, xarrays, IDR, rbtrees, lists, RCU, spinlocks, mutexes, wait queues, atomics/refcounts/krefs, workqueues, net namespaces, RPC transports, RPC credentials, GSS credential data, and string/address helpers.

Local NFS server dependencies are pulled through `xdr4.h`, `xdr4cb.h`, `vfs.h`, `current_stateid.h`, `netns.h`, `pnfs.h`, `filecache.h`, and `trace.h`. The file calls into local helpers for file acquisition and permissions (`nfsd_file_acquire*`, `nfsd_open_break_lease()`, `nfsd_permission()`), callback transport and callback RPC scheduling (`nfsd4_init_cb()`, `nfsd4_run_cb()`, `nfsd4_probe_callback*()`, `nfsd4_shutdown_callback()`), client tracking (`nfsd4_client_tracking_init/exit`, record create/remove/check/grace-done), pNFS layout return and shutdown paths, inter-server copy cleanup, XDR replay encoding, nfsdfs client directories, and tracepoints/stat counters.

Build-time feature dependencies are visible through `CONFIG_NFSD_PNFS`, `CONFIG_NFSD_SCSILAYOUT`, `CONFIG_NFSD_V4_2_INTER_SSC`, and `CONFIG_SUNRPC_DEBUG`. These conditionally add pNFS layout state, SCSI layout fencing, server-to-server-copy delayed unmount handling, and debug session dumps.

## Integration Points

The file integrates upward with the NFSv4 compound operation table: operation handlers manipulate `struct nfsd4_compound_state`, `union nfsd4_op_u`, current filehandles, current stateid, replay owners, and session slots. It also integrates with response encoding through slot replay caching, especially `nfsd4_replay_cache_entry()` and `nfsd4_store_cache_entry()`.

It integrates downward with VFS and lock infrastructure. Open state keeps cached `nfsd_file` references by access mode. Share reservation checks are enforced before file access is handed out. POSIX locks are represented as Linux `file_lock`s with `nfsd_posix_mng_ops`; delegations are Linux leases with `nfsd_lease_mng_ops`. Lease break callbacks drive delegation recall and callback RPCs, while GETATTR conflicts may use CB_GETATTR to fetch delegated attributes before falling back to lease break and wait.

It integrates with client administration via nfsdfs. Client directories are created during `create_client()`, expose `info`, `states`, and `ctl` files, and `client_ctl_write()` can force-expire a client. The `states` seqfile walks the per-client IDR and formats open, lock, delegation, and layout state records.

It integrates with reboot recovery through grace-period locking, client tracking records, reclaim-complete accounting, and reclaim hash tables. It coordinates NFSv4 grace with the generic lock manager's grace period and records when grace is complete so future boots know which clients may reclaim.

It integrates with memory pressure through two shrinkers: one for session DRC slots and one per netns for courtesy clients/delegations. Shrinker callbacks avoid doing heavy destructive work directly where unsafe and instead schedule work on `laundry_wq`.

## Risks

Concurrency risk is high. Correctness depends on consistent lock ordering among `nn->client_lock`, `clp->cl_lock`, `fp->fi_lock`, `nn->deleg_lock`, `nn->blocked_locks_lock`, stateid `st_mutex`, stateid spinlocks, inode locks, lease context locks, and RCU. Several helpers document lock assumptions with `lockdep_assert_held()`, but many paths intentionally drop and reacquire locks around VFS, callback, or destroy work. Regressions can manifest as deadlocks, use-after-free, leaked stateids, or stale replay state.

Replay and seqid handling is subtle. v4.0 owner replay caches and v4.1 session slot caches have different rules. `nfsd4_bump_seqid()`, `nfsd4_cstate_assign_replay()`, close replay LRU handling, create-session slot caching, and `nfsd4_sequence()` replay matching all need to preserve protocol requirements. Returning the wrong error or mutating a slot on an error can break client retransmission behavior.

Delegation handling has multiple race windows. The code explicitly rechecks conflicts after installing leases, tracks filehandle aliasing, blocks recently recalled filehandles with a bloom-pair filter, handles callback failures and delayed revocation, and avoids v4.0 write delegations due to GETATTR/delegreturn pathologies. Changes here risk stale client caching, data visibility bugs, unnecessary delegation revokes, or delegation leaks.

Client expiry and courtesy-client behavior can invalidate live-looking state. The code attempts to expire courtesy clients to resolve share conflicts or reduce memory use, while protecting clients with active RPC users or blockers. Bugs can either keep dead clients forever or purge clients still needed for reclaim, locks, or callbacks.

Stateid generation and status-bit rules are protocol-sensitive. Sessions allow zero generation in some cases; old and future generations map to different errors; revoked and admin-revoked stateids need different handling; NFSv4.0 admin-revoked stateids may be dropped when first used. Small changes can cause Linux clients to retry forever or lose lock/delegation recovery.

Resource accounting is broad. Slabs, IDRs, xarrays, workqueues, callback refs, nfsd_file refs, VFS file refs, leases, POSIX locks, client krefs, stateowner refs, and stateid refs all interact. Error paths in open, delegation, session creation, and lock setup are especially sensitive because they often partially install state before later validation fails.

## Test and Build Signals

Compile-time signals come from building NFSD with representative configurations: base NFSv4 server, `CONFIG_NFSD_PNFS`, `CONFIG_NFSD_SCSILAYOUT`, `CONFIG_NFSD_V4_2_INTER_SSC`, and `CONFIG_SUNRPC_DEBUG`. Useful warning classes include missing prototypes, lockdep annotations, refcount misuse, RCU misuse, and config-specific unused or missing symbols.

Runtime validation should exercise:

- NFSv4.0 client establishment through SETCLIENTID/CONFIRM and v4.1+ establishment through EXCHANGE_ID/CREATE_SESSION/SEQUENCE.
- Session replay and slot behavior: duplicate SEQUENCE, duplicate COMPOUND with cached and uncached replies, slot in-use handling, bad slot and bad seqid errors, and slot shrink/growth under memory pressure.
- OPEN create, open upgrade, OPEN_CONFIRM, OPEN_DOWNGRADE, CLOSE replay, share deny conflicts, and all-zero/all-one stateid IO permission checks.
- LOCK, blocking LOCK with callback notify, LOCKT, LOCKU, RELEASE_LOCKOWNER, lock reclaim during grace, and lock denial owner formatting.
- Delegation grant, recall, DELEGRETURN, recall timeout/revocation, GETATTR conflict with write delegations, delegated timestamp update/clamping, directory delegation, and delegation limit recall-any behavior.
- Grace-period and reclaim behavior across server restart: reclaim records, RECLAIM_COMPLETE, forced grace end, v4.0 first-OPEN reclaim completion, and rejection after grace.
- Client expiry paths: lease timeout to courtesy state, courtesy reaping, forced expiry via nfsdfs `ctl`, max-client trimming, and active RPC user protection.
- Shutdown and namespace teardown with active sessions, callbacks, delegations, blocked locks, async copies, and copy-notify state.

Instrumentation already present in the file is a strong test signal: `trace_nfsd_*` calls cover client IDs, sessions, callbacks, delegations, grace, slot seqids, opens, and preprocess paths; `WARN_ON_ONCE()` and `BUG_ON()` catch impossible state; nfsdfs `states` output exposes live state for manual and automated inspection. Lockdep, KASAN, KCSAN, kmemleak, and fault injection are particularly valuable because many failures are ordering, lifetime, or cleanup bugs rather than simple return-code mistakes.
