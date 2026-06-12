# Research: sources/linux/fs/ocfs2/dlm/dlmdomain.c

## Purpose
`dlmdomain.c` owns OCFS2 DLM domain lifecycle: module initialization, domain registration/join, join negotiation, domain leave, lock migration on shutdown, debugfs setup, heartbeat/network handler registration, and eviction callbacks.

## Important APIs/Data Structures
- Global domain registry: `dlm_domain_lock`, `dlm_domains`, and `dlm_domain_events`.
- Lock-resource hash helpers: `__dlm_insert_lockres()`, `__dlm_unhash_lockres()`, `__dlm_lookup_lockres_full()`, `__dlm_lookup_lockres()`, and `dlm_lookup_lockres()`.
- Domain references: `dlm_grab()`, `dlm_put()`, `dlm_domain_fully_joined()`, and static `dlm_ctxt_release()`.
- Public domain lifecycle: `dlm_register_domain()` and `dlm_unregister_domain()`.
- Join protocol handlers: `dlm_query_join_handler()`, `dlm_assert_joined_handler()`, `dlm_cancel_join_handler()`, `dlm_query_region_handler()`, and `dlm_query_nodeinfo_handler()`.
- Eviction callback APIs: `dlm_setup_eviction_cb()`, `dlm_register_eviction_cb()`, `dlm_unregister_eviction_cb()`, and `dlm_fire_domain_eviction_callbacks()`.
- Key structures include `struct dlm_ctxt`, `struct dlm_protocol_version`, join/query message structs, node maps, and domain join maps.

## Control Flow
Module init creates MLE, lock-resource, and lock slab caches, registers global join handlers, and creates the debugfs root. Domain registration first looks for an existing joined context; compatible callers share it and increment `num_joins`. If none exists, it allocates a `dlm_ctxt`, hashes are allocated by page vector, debugfs subroot is created, and `dlm_join_domain()` starts network handlers, DLM threads, recovery thread, debugfs files, and the workqueue.

Joining queries all live nodes with `DLM_QUERY_JOIN_MSG`. Existing members reject joins during recovery, parallel joins, protocol mismatch, node-map mismatch, or leaving state. Accepted nodes are recorded in `yes_resp_map`, node/heartbeat-region compatibility is checked for protocol minor greater than 0, join asserts are sent, and the context becomes `DLM_CTXT_JOINED`.

Unregistration decrements `num_joins`. The final user transitions the context to shutdown, sends begin-exit notices when supported, kicks the DLM thread, repeatedly migrates all lock resources with `dlm_empty_lockres()`, marks the domain leaving, sends exit messages until the domain map clears, frees remaining MLEs, unregisters handlers, stops threads/workqueue, removes the context from `dlm_domains`, and drops the reference.

## Dependencies
- Cluster heartbeat and nodemanager APIs: live maps, node info, global heartbeat regions, callbacks, and node numbers.
- O2Net message registration and send APIs for join, domain, lock, recovery, migration, AST, deref, and unlock message types.
- Master/lock/recovery/thread code supplies handlers and lifecycle functions registered here: `dlm_master_request_handler()`, `dlm_create_lock_handler()`, `dlm_convert_lock_handler()`, recovery handlers, `dlm_launch_thread()`, `dlm_empty_lockres()`, and cache init/destroy functions.
- Debugfs lifecycle helpers from `dlmdebug.c`.

## Integration Points
- This file is the registration hub for most DLM network handlers, including handlers implemented in the other listed files.
- `dlmlock.c` relies on `dlm_get_lock_resource()` indirectly through master code and on domain state established here.
- `dlmmaster.c` uses domain maps and heartbeat notifications to maintain MLE node maps and clean lock resources during leave/recovery.
- Filesystem users enter through exported `dlm_register_domain()`/`dlm_unregister_domain()` and eviction callback APIs.

## Risks
- Lock ordering is explicitly documented and broad: `dlm_domain_lock`, `dlm->spinlock`, `res->spinlock`, `dlm->master_lock`, `dlm->ast_lock`, MLE spinlock, then lock spinlock. Violations can deadlock clustered operations.
- Join logic is sensitive to races with heartbeat, recovery, and simultaneous joiners. `-EAGAIN` backoff and join-cancel messages are part of correctness.
- Protocol negotiation mutates minor versions; callers must use the returned filesystem protocol after successful registration.
- Shutdown migration loops until hash buckets are empty; stale refs, dirty tracking, or failed migration can delay unregister indefinitely.
- Node maps are converted to byte arrays for wire format to avoid endian issues; changing map layout can break mixed-endian clusters.

## Test/Build Signals
- Build signals: module init must link all handler symbols registered here and compile both debugfs configurations.
- Join tests should cover first node, multi-node join, simultaneous join retry, protocol mismatch, node-map mismatch, global heartbeat region mismatch, and online node removal data mismatch.
- Shutdown tests should verify final unregister migrates lock resources, sends exit messages, clears domain maps, and releases debugfs/workqueue/thread resources.
- Runtime signals include `o2dlm: Node ... joins/leaves domain ...` notices, debugfs `dlm_state` maps, and absence of stuck `dlm_domain_events` waiters.
