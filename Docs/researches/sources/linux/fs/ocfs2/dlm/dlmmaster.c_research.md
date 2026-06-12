# Research: sources/linux/fs/ocfs2/dlm/dlmmaster.c

## Purpose
`dlmmaster.c` implements lock-resource mastery for OCFS2 DLM. It allocates and frees lock resources and master-list entries (MLEs), discovers or elects the master for a lock name, maintains remote reference maps, asserts mastery, handles dereference messages, migrates lock resources during shutdown, and cleans MLEs during recovery.

## Important APIs/Data Structures
- Slab lifecycle: `dlm_init_mle_cache()`, `dlm_destroy_mle_cache()`, `dlm_init_master_caches()`, and `dlm_destroy_master_caches()`.
- Lock-resource lifetime: `dlm_new_lockres()`, `dlm_lockres_put()`, `dlm_lockres_set_refmap_bit()`, `dlm_lockres_clear_refmap_bit()`, inflight-ref helpers, and AST-reservation helpers.
- Master lookup/election: `dlm_get_lock_resource()`, `dlm_master_request_handler()`, `dlm_assert_master_handler()`, `dlm_assert_master_post_handler()`, and `dlm_dispatch_assert_master()`.
- Deref path: `dlm_drop_lockres_ref()`, `dlm_deref_lockres_handler()`, `dlm_deref_lockres_done_handler()`, and the deferred deref worker.
- Migration/recovery: `dlm_empty_lockres()`, `dlm_finish_migration()`, `dlm_migrate_request_handler()`, `dlm_clean_master_list()`, and `dlm_force_free_mles()`.
- Key structures are `struct dlm_lock_resource`, `struct dlm_master_list_entry`, `struct dlm_migratable_lockres`, `struct dlm_node_iter`, lock queues, refmaps, and `DLM_MLE_BLOCK`/`DLM_MLE_MASTER`/`DLM_MLE_MIGRATION`.

## Control Flow
`dlm_get_lock_resource()` first looks for an existing lock resource and pins it with an inflight reference. If none exists, it allocates a lockres and MLE, checks the master hash for competing mastery or migration, inserts the lockres in-progress, and either waits on a blocking MLE or sends master requests to voting nodes. Responses populate `response_map`, `maybe_map`, and `master`; when voting completes the lowest maybe node asserts mastery and sets `res->owner`.

Incoming master requests return YES if this node owns the resource, NO if another owner is known or a block/migration MLE says not to participate, MAYBE if this node may be competing, and ERROR for transient recovering/migrating states. Owners dispatch assert-master work to clean MLEs on lower nodes and set refmap bits for requesters.

Assert-master handling validates MLE/lockres state, updates ownership, wakes waiting MLEs, reports whether the receiver has a mastery reference, and uses a post handler to clear `DLM_LOCK_RES_SETREF_INPROG`. Deref handling clears remote refmap bits immediately unless setref is in progress; if so, it defers until the assert path is done and sends `DLM_DEREF_LOCKRES_DONE`.

Migration starts when a local master has no local locks but has nonlocal locks or remote refs. The old master selects a target, creates a migration MLE, blocks dirtying, waits for ASTs to drain, sends lockres state, waits for the target to assert master, then removes nonlocal locks and refs. The new master finishes migration by notifying other nodes, asserting mastery, and finally asserting back to the old master.

## Dependencies
- Domain maps, heartbeat notifications, and handler registration from `dlmdomain.c`.
- Lock and AST behavior from `dlmlock.c`, `dlmconvert.c`, `dlmast.c`, and common DLM helpers.
- O2Net message transport for master request/assert, deref, migrate request, and migrated lockres transfer.
- Recovery helpers and state lists for dead-node cleanup, recovery maps, and lockres recovery transitions.
- Debug helpers from `dlmdebug.c` for invariant failures.

## Integration Points
- `dlmlock.c` calls `dlm_get_lock_resource()` before new locks and drops inflight refs after lock acquisition.
- `dlmdomain.c` registers this file's network handlers and calls `dlm_empty_lockres()`/`dlm_force_free_mles()` during final domain leave.
- `dlmdomain.c` also calls `dlm_hb_event_notify_attached()` so heartbeat changes update attached MLE node maps.
- Recovery code calls `dlm_clean_master_list()` when nodes die, and migration code coordinates with lockres send/receive paths outside this file.

## Risks
- MLE reference accounting is complex: normal refs, `inuse`, extra refs for block/migration MLEs, and assert-master cleanup must balance or waiters can use freed MLEs.
- The lock ordering across `dlm->spinlock`, `dlm->master_lock`, `res->spinlock`, and MLE locks is delicate; several paths intentionally drop and reacquire locks to avoid inversion.
- Mastery is race-prone around node death, migration, and recovery. Node-map changes return `-EAGAIN` to restart voting; ignoring that can assign the wrong owner.
- Refmap correctness controls lockres lifetime on the master. Missing `DLM_ASSERT_RESPONSE_MASTERY_REF` or deref-done handling can leak resources or purge live ones.
- Migration relies on AST reservation and dirty blocking. A missed `dlm_lockres_release_ast()` or stale dirty bit can hang migration and domain shutdown.

## Test/Build Signals
- Build signals: all message handlers registered by `dlmdomain.c` must link, and struct sizes must match O2Net registrations.
- Mastery tests should cover first master election, competing masters, remote request to existing owner, node death during voting, and assert-master cleanup.
- Refmap tests should cover remote lock acquisition, deref while setref is in progress, deref-done purge, and stale deref rejection.
- Migration tests should cover shutdown migration target selection, target death, old-master death, MLE cleanup, nonlocal lock removal, and recovery of unknown owners.
- Runtime signals include MLE/debugfs state, refmap dumps, `DLM_LOCK_RES_MIGRATING` wait behavior, and absence of stuck waiters on MLE or lockres wait queues.
