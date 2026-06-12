# Research: sources/linux/fs/nfs/delegation.c

## Purpose
`delegation.c` implements NFSv4 file and directory delegation lifecycle management. It installs and updates delegations, checks delegated access, returns delegations synchronously or asynchronously, handles server recalls/revocations/reclaims, reaps expired state, exposes delegation stateids to open/lock paths, and maintains delegation LRU/return/hash lists.

## Important APIs/Data Structures
- `struct nfs_delegation` instances are hashed by filehandle, linked per server, optionally linked on return/LRU/delayed lists, refcounted, RCU-freed, and protected by a per-delegation spinlock.
- Install/update APIs: `nfs_inode_set_delegation()` and `nfs_inode_reclaim_delegation()`.
- Query/copy APIs: `nfs4_get_valid_delegation()`, `nfs4_have_delegation()`, `nfs4_check_delegation()`, `nfs4_copy_delegation_stateid()`, `nfs4_refresh_delegation_stateid()`, and `nfs4_delegation_flush_on_close()`.
- Return APIs: `nfs4_inode_return_delegation()`, `nfs4_inode_set_return_delegation_on_close()`, `nfs4_inode_return_delegation_on_close()`, `nfs_async_inode_return_delegation()`, and `nfs_client_return_marked_delegations()`.
- Recovery APIs: `nfs_delegation_mark_reclaim()`, `nfs_delegation_reap_unclaimed()`, `nfs_test_expired_all_delegations()`, `nfs_reap_expired_delegations()`, and `nfs_remove_bad_delegation()`.
- `nfs4_delegation_hash_alloc()` sizes the filehandle hash table from the delegation watermark.

## Control Flow
1. `nfs_inode_set_delegation()` allocates a delegation, then under the client lock either installs it, updates an existing matching delegation, rejects duplicate non-upgrade delegations, or detaches and returns an older delegation.
2. Validity checks read the inode's RCU delegation pointer, filter revoked/returning delegations, enforce requested read/write modes, and optionally require delegated time attributes.
3. A delegation return starts by setting `NFS_DELEGATION_RETURNING`, clearing delegated verifier state, breaking leases, flushing writeback when synchronous, reclaiming delegated opens and locks when necessary, and calling `nfs4_proc_delegreturn()`.
4. Async recall paths mark delegations on `server->delegations_return`, set client state bits, and let the NFSv4 state manager drain them with `nfs_client_return_marked_delegations()`.
5. Close paths either return immediately when no opens remain or place delegations on an LRU. The LRU also enforces `delegation_watermark`.
6. Revocation paths mark stateids invalid, decrement active counts, clear delegated verifier state, detach returned delegations, and trigger open-state recovery.
7. Lease recovery marks delegations for reclaim or expiration testing; reapers iterate server delegation lists under RCU, grab inodes and creds, test/free expired state through minor-version ops, and reschedule when server reboot state interrupts scanning.

## Dependencies
- NFSv4 state/open/lock procedures such as `nfs4_proc_delegreturn()`, `nfs4_open_delegation_recall()`, and `nfs4_lock_delegation_recall()`.
- Client/server structures from NFS core, including `cl_superblocks`, `cl_lock`, client state bits, server delegation lists, and active delegation counters.
- VFS lease, lock, inode, writeback, credential, RCU, and spinlock APIs.
- State manager scheduling and recovery helpers such as `nfs4_schedule_state_manager()` and `nfs4_wait_clnt_recover()`.
- Tracepoints from `nfs4trace.h`.

## Integration Points
- `callback_proc.c` calls delegation lookup and async return when processing CB_GETATTR and CB_RECALL.
- NFS open/read/write/attribute paths use delegation query/copy helpers to avoid RPCs or select stateids.
- `client.c` initializes server delegation lists and active counters consumed here.
- Recovery and state manager code consume client state bits set by delegation return, delayed return, reclaim, and expiration paths.

## Risks
- Locking is intricate: RCU protects inode delegation pointers and server lists, `cl_lock` protects attach/detach, `delegations_lock` protects return/LRU lists, and each delegation has its own lock. Lock-order changes are high risk.
- Refcount ownership differs by list membership and RCU lookup. Missing `nfs_put_delegation()` on a detach/return path would leak; premature puts can UAF under callback pressure.
- `nfs_inode_set_delegation()` returns `status` initialized to zero even when duplicate delegation rejection frees the new delegation; callers see success although no new delegation was installed.
- State recovery paths can restart scans repeatedly and rely on generation counters to avoid spinning on the same delegation.
- Directory delegations are globally controllable through `directory_delegations`; disabling them forces return-on-close behavior in query paths.

## Test/Build Signals
- Build requires NFSv4 delegation support; directory delegation and watermark behavior are controlled by module parameters.
- Tests should cover read/write delegation install, write-upgrade, duplicate rejection, recall return, return-on-close, LRU watermark eviction, revoked/bad stateid handling, reclaim after server reboot, and expiration testing.
- Useful observability includes tracepoints for set/reclaim/detach/recall operations and active delegation counters on `struct nfs_server`.
