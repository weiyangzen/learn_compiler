# Research: sources/linux/net/netfilter/nf_tables_api.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_18b4f182048f_0001: lines 1-10478
- chunk_4ab213465039_0002: lines 10479-12266

## Synthesized Findings

### chunk_18b4f182048f_0001 lines 1-10478

# Chunk Research: chunk_18b4f182048f_0001

Source path: `sources/linux/net/netfilter/nf_tables_api.c`
Line range: 1-10478

## Scope

This chunk covers the first major portion of the Linux nftables netlink API implementation. It defines global registries, netlink attribute policies, transaction allocation/staging helpers, object lookup helpers, and most handlers for table, chain, rule, set, set element, stateful object, flowtable, and generation-id messages. The chunk reaches into the beginning of commit-time machinery through rule blob preparation, chain commit switching, object deletion helpers, and the start of transaction-GC support, but the full commit, abort, module-autoload, register/data parsing, net namespace lifecycle, and module init/exit paths continue after line 10478.

## APIs And Entry Points

Primary netlink callbacks registered in `nf_tables_cb[]` include:

- Table operations: `nf_tables_newtable()`, `nf_tables_gettable()`, `nf_tables_deltable()`.
- Chain operations: `nf_tables_newchain()`, `nf_tables_getchain()`, `nf_tables_delchain()`.
- Rule operations: `nf_tables_newrule()`, `nf_tables_getrule()`, `nf_tables_delrule()`.
- Set operations: `nf_tables_newset()`, `nf_tables_getset()`, `nf_tables_delset()`.
- Set element operations: `nf_tables_newsetelem()`, `nf_tables_getsetelem()`, `nf_tables_delsetelem()`.
- Stateful object operations: `nf_tables_newobj()`, `nf_tables_getobj()`, `nf_tables_delobj()`.
- Flowtable operations: `nf_tables_newflowtable()`, `nf_tables_getflowtable()`, `nf_tables_delflowtable()`.
- Generation query: `nf_tables_getgen()`.

Exported registration and integration APIs visible in this chunk include `nft_register_chain_type()`, `nft_unregister_chain_type()`, `nft_register_expr()`, `nft_unregister_expr()`, `nft_register_obj()`, `nft_unregister_obj()`, `nft_obj_notify()`, `nft_register_flowtable_type()`, `nft_unregister_flowtable_type()`, `nft_flowtable_lookup()`, `nf_tables_deactivate_flowtable()`, `nft_hook_find_ops()`, `nft_hook_find_ops_rcu()`, `nf_tables_bind_chain()`, `nf_tables_unbind_chain()`, set element helpers such as `nft_set_elem_init()`, `nft_set_elem_destroy()`, `nf_tables_set_elem_destroy()`, `nft_set_elem_expr_alloc()`, `nft_set_elem_expr_destroy()`, `nft_set_elem_expr_clone()`, and transaction-destruction flush helper `nf_tables_trans_destroy_flush_work()`.

Several helper APIs used by expressions and set/object backends are only declared or referenced here and implemented later in the file, including `nft_validate_register_store()`, `nft_data_init()`, `nft_data_release()`, and `nft_data_dump()`.

## Control Flow

The common request path is netlink policy validation, lookup of the containing table or object, context construction with `nft_ctx_init()`, semantic validation, object allocation or deactivation, then staging of an `nft_trans` item on `nft_pernet(net)->commit_list`. Mutating callbacks are marked `NFNL_CB_BATCH`, so this chunk mostly prepares state for a later batch commit/abort phase rather than making every change final immediately.

Tables are looked up by name or handle with owner checks. `nf_tables_newtable()` creates a table, initializes chain hash/list heads, assigns a handle, queues `NFT_MSG_NEWTABLE`, and links it into the per-net table list. Updates are restricted mostly to dormant/owner flags via `nf_tables_updtable()`. Deletion may flush a named table or all matching tables, recursively staging rule, set, flowtable, object, chain, and table deletion transactions.

Chains can be regular chains or base chains. Base-chain creation parses hook metadata, resolves chain type modules, allocates optional per-cpu counters, initializes hook ops, creates an empty rule blob, queues a transaction, inserts into both the table chain list and chain rhashtable, and finally registers netfilter hooks. Updates support policy/counter replacement, rename, and netdev hook additions. Deletion can either remove selected netdev hooks from a base chain or recursively delete rules then the chain itself.

Rules are created by parsing expression netlink attributes into `nft_expr_info`, allocating one packed `struct nft_rule` with inline expression storage and optional userdata, initializing expressions, optionally building flow-offload state, incrementing the chain use count, staging a transaction, and inserting the rule relative to a handle or transaction-local id. Replacements are modeled as staged delete plus staged new rule. Deletion stages `NFT_MSG_DELRULE`, creates offload delete state if needed, deactivates the rule for the next generation, decrements chain use, and calls expression deactivate callbacks.

Sets are selected through `nft_select_set_ops()` based on flags, descriptor, and implementation estimates. `nf_tables_newset()` validates flags and key/data/object/timeout/concat/expression shape, supports id-based anonymous-set lookup in the current transaction, initializes the backend, allocates optional set-level expressions, queues a set transaction, and links the set to the table. Existing named sets can be checked for shape equality and queued as update transactions for timeout/gc/size metadata. Deletion rejects busy sets and stages deactivation/destruction.

Set element creation is the most stateful path in this chunk. `nft_add_set_elem()` parses element flags, key/key_end, map data, object refs, timeout/expiration, userdata, and per-element or cloned set expressions. It validates verdict data against all map bindings, constructs an extension template, initializes private element memory, enforces max set size for non-catchall elements, allocates a transaction, inserts through backend or catchall logic, handles duplicate/update semantics for timeouts, and queues a collapsed element transaction when possible. Deletion parses a lookup element, deactivates backend or catchall entry, drops data/object references, and queues `NFT_MSG_DELSETELEM`. Flush uses backend walks plus catchall traversal.

Stateful objects use a global name rhashtable keyed by table pointer plus object name. New object handling resolves a type module, initializes backend-private object state, assigns a handle/name/userdata, queues a transaction, inserts into `nft_objname_ht`, and links into the table. Existing objects may be updated if the object ops provide `update`. Dump/get/reset paths call object `dump` callbacks and audit reset events.

Flowtables register flowtable types globally and manage netdev ingress hook sets. Creation resolves the per-family flowtable type, initializes `nf_flowtable`, parses hook devices, queues a transaction, registers flowtable hooks through backend `setup(FLOW_BLOCK_BIND)` plus `nf_register_net_hook()`, then links the flowtable. Updates add hooks and enforce immutable HW offload flag. Deletion can remove selected hooks or the whole flowtable. The netdevice notifier handles register/unregister/changename events under the nft commit mutex to dynamically add/remove matching hook ops.

Near the chunk end, `nf_tables_validate()` performs deferred whole-table validation for tables marked `NFT_VALIDATE_NEED`/`DO`. Commit-preparation code builds next-generation packed rule blobs per changed chain, and `nf_tables_commit_chain()` swaps generation-specific blobs with RCU freeing of old blobs. Full commit iteration starts after this chunk.

## State And Data Structures

Global state includes expression, object-type, flowtable-type, and GC lists, two spinlocks for destroy/GC lists, global chain type slots indexed by family/type, the object-name rhashtable, and `nf_tables_net_id`. Per-net nftables state is reached through `nft_pernet(net)` and includes table lists, commit lists, binding lists, notify lists, module request lists, destroy work, and validation state.

Core lifetime state uses nftables generation masks. Mutating paths generally call `nft_activate_next()`, `nft_deactivate_next()`, `nft_is_active_next()`, and `nft_active_genmask()` so lookups and dumps can see current or next-generation views consistently. Rules also maintain packed datapath blobs `blob_gen_0`, `blob_gen_1`, and `blob_next` for RCU-safe rule traversal.

Reference counts and use counts protect object lifetimes: tables count chains/sets/objects/flowtables, chains count rules and verdict references, sets count bindings and elements, objects and flowtables count users, and module refs are taken for expression/object/chain/flowtable types. Anonymous sets/chains have special binding transactions so later commit or abort can decide whether to keep or destroy them.

Netdev hook state is represented by `struct nft_hook` containing an interface name or prefix plus an ops list. Base chains and flowtables own hook lists, while hook add/remove updates use temporary `nft_trans_hook` lists. Hook destruction is RCU-deferred when hook lists are visible to packet path readers.

Set element state is extension-template based. Optional extensions include key, key_end, data, expressions, object reference, flags, timeout, and userdata. Catchall elements are held on a separate `catchall_list`; ordinary elements are owned by backend set ops.

## Dependencies

This chunk depends heavily on Linux kernel netlink, nfnetlink, netfilter hook, RCU, rhashtable, module, per-net, audit, flowtable, and netdevice notifier facilities. It includes public nftables headers from `linux/netfilter/nf_tables.h` and private core/offload headers from `net/netfilter/`.

Backend dependencies are supplied through operation tables:

- `struct nft_expr_type` and `struct nft_expr_ops` for expression parse/init/dump/validate/activate/deactivate/clone/destroy behavior.
- `struct nft_set_ops` and built-in set type instances such as hash, rhashtable, bitmap, rbtree, and pipapo variants.
- `struct nft_object_type` and `struct nft_object_ops` for stateful object init/dump/update/destroy.
- `struct nft_chain_type` for base-chain hook functions and type validation.
- `struct nf_flowtable_type` for flowtable init/free/setup/hook behavior.

Optional module autoload is initiated through `nft_request_module()` with names like `nft-chain-*`, `nft-expr-*`, `nft-obj-*`, and `nf-flowtable-*`. The actual module autoload drain and cleanup paths continue after this chunk.

## Risks And Edge Cases

Transaction staging creates many split lifetimes: an object can be linked into visible lists but not yet committed, or deactivated from the next generation but still visible to current readers. Correctness depends on later commit/abort paths preserving use counts, generation masks, RCU grace periods, notification order, and module references.

Netdev hooks are especially race-prone. Chain and flowtable creation register hooks last to avoid packet traversal before structures are fully initialized; unregister/free paths defer hook memory with RCU. Update paths must reject duplicate hooks both in live hook lists and already-staged transactions. Table dormant updates intentionally block hook games in one transaction.

Rule validation is deferred and recursive. Expressions and set verdicts can cause jump/goto validation, with depth bounded by `NFT_JUMP_STACK_SIZE` and per-chain validation state tracking hook/type/depth. Invalid interaction with deferred validation could admit loops or wrong base-chain jumps if expression validate callbacks do not follow the expected contract.

Set element paths have multiple subtle cases: interval end markers cannot carry payload, catchall elements bypass backend insert/remove, duplicate elements can become timeout updates, set maximum size accounts for deactivated elements and backend adjustments, and map/object data reference counts are intentionally activated/deactivated at different transaction phases.

Memory sizing is guarded in several places but remains sensitive: rule inline expression size is limited to 12-bit `dlen`, set extension offsets are limited to `U8_MAX`, transaction element collapse is capped by `NFT_MAX_SET_NELEMS`, and packed rule blob construction rejects sizes over `INT_MAX`.

Reset dump operations for rules, set elements, and objects combine read-side dumps with reset/audit behavior. The exact reset side effects depend on backend `dump(..., reset)` implementations outside this chunk.

## Unresolved Cross-Chunk References

The report stops at line 10478, just before the rest of transaction GC and most commit/abort implementation. Later lines must be consulted for `nft_trans_gc_work_done()` body, GC queue APIs, full `nf_tables_commit()`, `nf_tables_abort()`, commit notifications, audit collection, module autoload cleanup, and final release behavior.

Register/data helper definitions are outside this chunk: `nft_parse_register*`, `nft_validate_register_store()`, `nft_data_init()`, `nft_data_release()`, verdict parsing/dumping, and table release on net namespace teardown. These are required to fully verify expression register safety and data reference ownership.

Per-net initialization, netlink subsystem registration, notifier registration, object rhashtable initialization/destruction, and module init/exit are also outside the requested range. They determine how the global lists, rhashtables, work items, and notifiers visible here are created and torn down.

The exact semantics of backend operations referenced in this chunk are distributed across expression modules, set implementations, object implementations, chain type modules, flowtable code, and offload helpers. This chunk shows how they are called and how errors are handled, but not whether each backend honors the API contracts.


### chunk_4ab213465039_0002 lines 10479-12266

# Chunk Research: chunk_4ab213465039_0002

Source path: `sources/linux/net/netfilter/nf_tables_api.c`
Line range: 10479-12266

## Scope

This chunk covers the tail end of nf_tables transaction garbage-collection helpers, the main nf_tables commit and abort paths, exported helpers for chain dependency validation, register parsing, and data/verdict parsing, plus per-network teardown and module init/exit registration. The first line is inside `nft_trans_gc_work_done()`; its signature and some related GC helpers begin in the previous chunk.

## APIs and Entry Points

- `nft_trans_gc_alloc()`, `nft_trans_gc_elem_add()`, `nft_trans_gc_queue_async()`, `nft_trans_gc_queue_async_done()`, `nft_trans_gc_queue_sync()`, `nft_trans_gc_queue_sync_done()`, `nft_trans_gc_catchall_async()`, and `nft_trans_gc_catchall_sync()` manage batched set-element GC transactions for asynchronous workers and synchronous commit-lock-held callers.
- `nf_tables_commit()` is the nfnetlink subsystem commit callback. It validates pending transactions, prepares rule generations, flips the active generation cursor, applies every transaction type, sends notifications, writes audit records, advances GC sequencing, and hands committed transactions to deferred destroy work.
- `nf_tables_abort()` and `__nf_tables_abort()` are the nfnetlink abort path. They unwind pending transactions in reverse order, optionally revalidate, restore references/state, run set abort callbacks, synchronize RCU, free created objects, handle module autoload requests, and release `commit_mutex`.
- `nf_tables_valid_genid()` is the nfnetlink generation-id gate. It locks `commit_mutex`, stamps the pernet timestamp, compares the userspace genid with `nft_base_seq(net)`, and intentionally leaves the mutex held on success for the subsequent commit/abort callback.
- `nf_tables_subsys` registers this file's nfnetlink callbacks: `.commit = nf_tables_commit`, `.abort = nf_tables_abort`, and `.valid_genid = nf_tables_valid_genid`.
- Exported helper APIs in this chunk include `nft_chain_validate_dependency()`, `nft_chain_validate_hooks()`, `nft_parse_u32_check()`, `nft_dump_register()`, `nft_parse_register_load()`, `nft_parse_register_store()`, and `nft_data_init()`.
- `nft_verdict_dump()`, `nft_data_release()`, and `nft_data_dump()` are global helper functions visible in this file chunk, although only some are explicitly exported here.
- `nf_tables_init_net()`, `nf_tables_pre_exit_net()`, `nf_tables_exit_net()`, and `nf_tables_exit_batch()` implement `pernet_operations` for nf_tables per-network state.
- `nf_tables_module_init()` and `nf_tables_module_exit()` are the module init/exit endpoints declared through `module_init()` and `module_exit()`.
- `nft_rcv_nl_event()` is registered as a netlink notifier and releases non-persistent owner tables when the owning netlink port exits.

## Control Flow

- GC work first moves the global `nf_tables_gc_list` into a local list under `nf_tables_gc_list_lock`, then processes each `nft_trans_gc`. `nft_trans_gc_work_done()` locks the pernet `commit_mutex`, rejects stale batches when `gc_seq` no longer matches or the set is dead, otherwise deactivates/removes the queued set elements and defers object destruction through `call_rcu()`.
- Async GC batching uses `nft_trans_gc_space()` as a capacity test. Full batches are queued to the global work item, and a fresh batch is allocated with the caller-provided `gc_seq`. Empty async batches are destroyed immediately.
- Sync GC batching requires `commit_mutex` according to `lockdep_commit_lock_is_held()`. Full or finished batches bypass workqueue scheduling and go straight to `call_rcu()`, because the control-plane commit path already provides serialization.
- Catchall GC scans `set->catchall_list`. The async variant marks expired elements dead and queues their private element pointers. The sync variant uses `nft_net_tstamp()`, deactivates element data, removes catchall list nodes, and queues the element for eventual free.
- `nf_tables_commit()` returns early when `commit_list` is empty, otherwise initializes an `nft_ctx`, checks binding transactions for unbound anonymous sets or bound chains, validates the ruleset, commits flow-rule offload state, allocates per-table audit data, and prepares next-generation rule arrays for rule add/delete transactions.
- After preparation, commit publishes all chain generation arrays, bumps `net->nft.base_seq` with release ordering, begins an odd/even GC sequence window, advances `net->nft.gencursor`, and then walks `commit_list` applying transaction effects by message type.
- Commit transaction handling covers tables, chains, rules, sets, set elements, objects, and flowtables. Common operations include clearing new objects into the active generation, deleting old objects from RCU lists, unregistering hooks, issuing per-object notifications, deactivating expressions or set payloads, destroying hardware-offload flow rules, and placing sets that need backend callbacks onto `set_update_list`.
- Commit finalization runs set backend `commit()` callbacks, sends batched netlink notifications and generation notifications, emits audit records, ends the GC sequence, resets validation state, and calls `nf_tables_commit_release()` to splice transactions to `destroy_list` for asynchronous destroy work before unlocking `commit_mutex`.
- `nf_tables_module_autoload()` temporarily splices `module_list` out of pernet state, unlocks `commit_mutex`, calls `request_module()` for each request, marks requests done, relocks, and splices the list back. This is only reached from the abort path for autoload actions after the GC sequence has been closed.
- `__nf_tables_abort()` optionally validates for `NFNL_ABORT_VALIDATE`, then walks `commit_list` in reverse. It undoes each transaction type: new objects are removed or left for `nf_tables_abort_release()`, deleted objects are restored, refs are restored with `nft_use_inc_restore()` or `nft_use_dec_restore()`, hook registrations are undone, maps are reactivated, and flowtable/netdev hooks are rolled back.
- Abort queues set backend abort callbacks through `set_update_list`, synchronizes RCU after structural list changes, then performs a second reverse pass that removes every transaction from the list and frees or destroys objects created by aborted transactions through `nf_tables_abort_release()`.
- Register parsing converts legacy 128-bit register numbers and newer 32-bit register numbers into the internal 32-bit register index. Loads reject uninitialized registers by checking `ctx->reg_inited`; stores validate type/range and mark written registers with `bitmap_set()`.
- Data parsing uses nested netlink attribute policies. `nft_data_init()` accepts scalar values when `desc->type` is `NFT_DATA_VALUE`, and verdicts only when a non-NULL context is supplied and `desc->type` is `NFT_DATA_VERDICT`.
- Verdict init accepts immediate accept/drop/continue/break/return codes directly. Jump/goto verdicts require a chain name or chain id lookup in the next generation, reject base or bound chains, reject some set-element binding cases, increment the target chain use count, and store the chain pointer. `NF_QUEUE` and unknown verdict codes are rejected.
- Network namespace pre-exit unregisters hooks for non-owner tables. Namespace exit opens a GC sequence window, verifies no pending commit/set transactions, cleans autoload requests, cancels destroy work, destroys all non-owner tables, closes the GC sequence, unlocks, and warns if pernet lists remain populated.
- Module init registers subsystems in strict order: pernet ops, chain filter, core module, netdevice notifier, object-name rhashtable, offload support, netlink notifier, then nfnetlink subsystem last. Failure labels unwind in reverse order. Module exit unregisters nfnetlink first, then notifiers/offload/filter/route/pernet, waits for GC and RCU callbacks, destroys the object-name rhashtable, and exits the core module.

## State and Side Effects

- `nftables_pernet` state is central in this chunk: `tables`, `commit_list`, `destroy_list`, `commit_set_list`, `binding_list`, `module_list`, `notify_list`, `commit_mutex`, `destroy_work`, `gc_seq`, `validate_state`, and `tstamp` are initialized, mutated, or checked here.
- `gc_seq` acts as a control-plane/GC race detector. `nft_gc_seq_begin()` increments it to an odd busy value; `nft_gc_seq_end()` increments again to publish the stable value. Async GC work drops stale batches if the stored sequence no longer matches.
- Commit updates global packet-path visibility through `net->nft.base_seq` and `net->nft.gencursor`. The base sequence update uses `smp_store_release()` and avoids wrapping to zero.
- RCU list operations are pervasive: committed deletes use `list_del_rcu()`, hook updates use `list_splice_rcu()`, GC frees and transaction destruction are deferred with `call_rcu()` or destroy work, and abort/owner teardown use `synchronize_rcu()` before final object destruction.
- Reference counts and use counts are adjusted throughout. Examples include set refs in GC allocation/destruction, table/chain/object/flowtable `use` counters during commit/abort/teardown, and verdict target chain use counts in data init/release.
- Notifications accumulate on `notify_list`; `nft_commit_notify()` coalesces SKBs into batches up to `NLMSG_GOODSIZE` when report flags match, then sends to `NFNLGRP_NFTABLES`.
- Audit state is temporary per commit. `nf_tables_commit_audit_alloc()` builds one `nft_audit_data` per table, `nf_tables_commit_audit_collect()` aggregates operation counts, and `nf_tables_commit_audit_log()` logs and frees all audit records.
- Data/verdict initialization stores live object references in `struct nft_data`, especially jump/goto chain pointers, and callers must later release them through `nft_data_release()`.
- Netlink owner teardown can synchronously destroy tables associated with a dead netlink port. Persistent owner tables are orphaned by clearing `NFT_TABLE_F_OWNER` instead of being destroyed.

## Dependencies

- Relies on nf_tables core structures and helpers defined elsewhere in this source file and nf_tables headers: `struct nft_ctx`, `struct nft_trans`, transaction accessor helpers, `nft_clear()`, `nft_ctx_update()`, object destroy/release helpers, hook registration helpers, set element helpers, flowtable helpers, and validation helpers.
- Depends on Linux list, RCU, workqueue, mutex, spinlock, refcount, bitmap, notifier, pernet, netlink, audit, and module infrastructure.
- Uses nfnetlink callback contracts through `struct nfnetlink_subsystem`, `NFNL_ABORT_*` actions, `NETLINK_CB(skb).portid`, and netlink attribute parsing/dumping helpers.
- Uses netfilter constants and message types such as `NFT_MSG_NEWTABLE`, `NFT_MSG_NEWCHAIN`, `NFT_MSG_NEWSETELEM`, `NFT_DATA_VERDICT`, `NFT_REG32_00`, `NF_ACCEPT`, `NFT_JUMP`, and `NFNL_SUBSYS_NFTABLES`.
- Offload and hook integration depends on helpers outside this chunk, including `nft_flow_rule_offload_commit()`, `nft_flow_rule_destroy()`, `nft_offload_init/exit()`, netdevice notifier state, chain filter/route init, and flowtable hook unregister functions.
- `nft_objname_ht` and `nft_objname_ht_params` are initialized/destroyed here but declared earlier in the file. Their exact lookup semantics are outside this chunk.

## Risks and Maintenance Notes

- `nf_tables_commit()` has a clear point of no failure after publishing `base_seq` and beginning the GC sequence. Any new error path after that point would risk a partially published ruleset and inconsistent cleanup.
- Lock ownership is subtle. `nf_tables_valid_genid()` deliberately returns with `commit_mutex` held on success, and commit/abort paths are responsible for unlocking. `nf_tables_module_autoload()` temporarily drops the mutex and must run only after the GC sequence has been updated.
- GC correctness depends on `gc_seq`, `set->dead`, RCU ordering, and set refcounts. Missing sequence updates around structural teardown could allow async GC to touch stale set elements.
- Commit and abort transaction switch statements must remain symmetric. Adding a new `NFT_MSG_*` transaction type requires coordinated handling in commit, abort, abort release, audit counting if needed, destroy work, and likely earlier transaction construction chunks.
- Several paths destroy hardware offload flow rules both on commit and abort. Changes to offload lifetime must preserve the distinction between software rule lifetime and hardware flow-rule cleanup.
- Register initialization tracking is a validation safety feature. Expressions that load from registers must have prior stores visible through `ctx->reg_inited`; bypassing `nft_parse_register_store()` can produce false `-ENODATA` errors or miss uninitialized-register bugs.
- Verdict data contains chain references. Failure to pair successful jump/goto initialization with `nft_data_release()` leaks chain use counts and can prevent chain/table deletion.
- `nft_commit_notify()` mutates and frees SKBs while batching. It assumes all entries on `notify_list` are well-formed nf_tables notification SKBs and that report-compatible messages can be concatenated safely.
- Namespace and netlink-owner teardown destroy complex object graphs under `commit_mutex` and RCU synchronization. Bound chains are skipped during direct rule release in `__nft_release_table()`, so binding semantics from earlier chunks are required to reason about full lifetime coverage.
- Module init/exit ordering is dependency-sensitive. `nfnetlink_subsys_register()` is explicitly last so userspace cannot reach partially initialized nf_tables state.

## Unresolved Cross-Chunk References

- The signature and preceding context for `nft_trans_gc_work_done()` are just before this line range, along with `nft_trans_gc_setelem_remove()` and `nft_trans_gc_trans_free()` setup.
- The transaction allocation paths, transaction accessor macros, and destroy-work implementation that consume `commit_list` and `destroy_list` are outside this chunk.
- The full definitions of table, chain, rule, set, object, and flowtable create/update/delete transaction setup are in earlier chunks; this chunk shows how those pending transactions are committed or aborted.
- `nf_tables_validate()`, generation-mask helpers, set element activation/deactivation helpers, expression activation/deactivation helpers, and hook registration helpers are referenced but not defined here.
- The exact parser contracts for register/data helpers are shared with expression implementations outside this file; this chunk only shows the common validation and netlink conversion layer.
- The rhashtable object-name lookup state (`nft_objname_ht`) and `nf_tables_cb` callback table are registered here but defined outside this range.

