# Research: sources/linux/fs/ocfs2/dlm/dlmrecovery.c

## Purpose

`dlmrecovery.c` implements OCFS2 DLM node-failure recovery, recovery-master election, lock-resource remastering, and lock-state migration/reconstruction after a node leaves the cluster unexpectedly. It serializes cluster-wide recovery one dead node at a time, cleans local state for the dead node, elects a new recovery master via the special `$RECOVERY` lock, gathers per-node lock queues, finalizes new ownership, and resumes normal lock granting.

## Important APIs/Data Structures

- Recovery thread lifecycle: `dlm_launch_recovery_thread()`, `dlm_complete_recovery_thread()`, `dlm_kick_recovery_thread()`, and `dlm_recovery_thread()` drive background recovery for a `struct dlm_ctxt`.
- Work dispatch: `dlm_dispatch_work()` drains `dlm->work_list` on `dlm->dlm_worker`; recovery handlers enqueue `struct dlm_work_item` instances for sleeping/network work.
- Recovery state: `dlm->reco.dead_node`, `dlm->reco.new_master`, `dlm->reco.state`, `dlm->recovery_map`, `dlm->reco.node_data`, and `dlm->reco.resources` track the target node, elected master, per-node data collection, and affected lock resources.
- Wire handlers: `dlm_request_all_locks_handler()`, `dlm_reco_data_done_handler()`, `dlm_mig_lockres_handler()`, `dlm_master_requery_handler()`, `dlm_begin_reco_handler()`, and `dlm_finalize_reco_handler()` receive recovery protocol messages.
- Migration packets: `struct dlm_migratable_lockres` and `struct dlm_migratable_lock` carry lockres names, queue membership, cookies, lock modes, LVB data, and multi-packet completion flags.
- Cleanup helpers: `dlm_move_lockres_to_recovery_list()`, `dlm_finish_local_lockres_recovery()`, `dlm_free_dead_locks()`, and `dlm_do_local_recovery_cleanup()` reconcile local hash-table state after node death.

## Control Flow

`dlm_recovery_thread()` waits on `dlm->dlm_reco_thread_wq`, wakes when `recovery_map` has work or recovery state changes, and repeatedly calls `dlm_do_recovery()`. `dlm_do_recovery()` chooses a dead node from `recovery_map`, takes the recovery barrier with `dlm_begin_recovery()`, and either waits for another `new_master` or calls `dlm_pick_recovery_master()`.

Recovery master election uses `dlmlock()` on `$RECOVERY` in exclusive noqueue mode. The winner broadcasts `DLM_BEGIN_RECO_MSG` with `dlm_send_begin_reco_message()`, sets `reco.new_master`, releases the recovery lock, and enters `dlm_remaster_locks()`. Non-winners learn `reco.new_master` through `dlm_begin_reco_handler()`, mark the dead node locally if needed, and wait for finalization.

The master builds `dlm->reco.node_data` from the domain map, sends `DLM_LOCK_REQUEST_MSG` to each live node, and waits for `DLM_RECO_DATA_DONE_MSG`. Receivers queue `dlm_request_all_locks_worker()`, move lock resources owned by the dead node or unknown owner out of `dlm->reco.resources`, send each with `dlm_send_one_lockres()`, then report all done. The master processes `DLM_MIG_LOCKRES_MSG` in `dlm_mig_lockres_handler()` by pinning or allocating the local lockres, then `dlm_mig_lockres_worker()` replays the transferred queues through `dlm_process_recovery_data()`.

When all node data is complete, the master sends a two-stage finalize sequence. Stage 1 calls `dlm_finish_local_lockres_recovery()` on peers so recovered lock resources change owner and wake waiters. Stage 2 clears the recovery state through `__dlm_reset_recovery()` and wakes recovery threads for any next dead node.

Heartbeat callbacks feed the recovery path. `dlm_hb_node_down_cb()` fires eviction callbacks, calls `__dlm_hb_node_down()`, clears domain/live maps, performs local cleanup, and sets the recovery-map bit. `dlm_hb_node_up_cb()` only marks a node live; joined-domain membership is handled elsewhere.

## Dependencies

- Kernel primitives: kthreads, wait queues, workqueues, spinlocks, hlist/list APIs, bitmaps, timers/jiffies, page allocation, and endian helpers.
- OCFS2 cluster services: heartbeat and nodemanager callbacks plus `o2net_send_message()`/`o2net_send_message_vec()` for recovery protocol traffic.
- DLM internals from `dlmapi.h`, `dlmcommon.h`, and `dlmdomain.h`: lock modes, lock resources, lock cookies, LVB length, domain maps, lock allocation, lockres lookup/hash insertion, AST/BAST helpers, migration helpers, and reference management.
- The normal DLM thread in `dlmthread.c`: recovery dirties lock resources and calls `dlm_kick_thread()` so grants and AST/BAST delivery resume after ownership changes.

## Integration Points

- Registers as the implementation behind recovery-related message handlers declared in common DLM infrastructure.
- Cooperates with lock/unlock/convert paths by honoring `DLM_LOCK_RES_RECOVERING`, `DLM_LOCK_RES_MIGRATING`, `DLM_LOCK_RES_RECOVERY_WAITING`, and owner transitions.
- Calls `dlm_clean_master_list()`, `dlm_drop_lockres_ref()`, `dlm_finish_migration()`, `dlm_dispatch_assert_master()`, and related helpers from other DLM files to bridge recovery with normal mastery and migration code.
- Uses domain eviction notifications through `dlm_fire_domain_eviction_callbacks()` and heartbeat-attached callbacks through `dlm_hb_event_notify_attached()`.

## Risks

- Recovery is highly stateful and distributed; stale `dead_node`/`new_master` state, missed finalize messages, or inconsistent domain maps can stall all locking for the domain.
- Many allocation failures during recovery are retried or escalated with `BUG()`, so memory pressure in recovery paths is a serious availability risk.
- Lockres and lock reference counts are adjusted manually while moving entries among recovering, dirty, granted, converting, and blocked lists; imbalance can leak lock resources or free live locks.
- LVB validation is strict. Conflicting migrated LVB values or unexpected lock modes intentionally trigger `BUG()` because stale LVB data can corrupt clustered filesystem semantics.
- Network error handling assumes host-down errors are recoverable but treats many other errors as fatal, so protocol/status translation must remain consistent with `o2net`.

## Test/Build Signals

- Built as part of the OCFS2 DLM object set when the kernel is configured with OCFS2 support; this file depends on the DLM and cluster headers being built together.
- Useful build checks are full kernel compile coverage for `fs/ocfs2/dlm/` plus sparse/lockdep-style checks for spinlock and endian annotations.
- Runtime signals are cluster node-down/up recovery tests, forced recovery-master death during finalize, migration interrupted by node death, LVB preservation tests, and lock workload tests that verify waiters resume after `DLM_FINALIZE_RECO_MSG`.
- Logging via `mlog()` and `printk()` is extensive and acts as the primary in-tree diagnostic signal for recovery election, data collection, and finalization progress.
