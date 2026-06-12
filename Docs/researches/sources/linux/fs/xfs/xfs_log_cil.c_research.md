# Research: sources/linux/fs/xfs/xfs_log_cil.c

## Purpose
`xfs_log_cil.c` implements the XFS Committed Item List. The CIL aggregates committed transaction items in memory, supports relogging and ordering, batches them into checkpoint transactions, writes checkpoint start/data/commit records through the core log, and moves committed items into the AIL after the commit iclog reaches durable storage.

## Important APIs/data structures
- `xlog_cil_ticket_alloc` creates the per-checkpoint ticket that receives reservation space stolen from committing transactions.
- `xlog_cil_ctx_alloc`, `xlog_cil_ctx_switch`, and `struct xfs_cil_ctx` manage checkpoint contexts, sequence numbers, tickets, busy extents, item lists, log-vector chains, commit LSNs, and push work.
- Per-CPU `struct xlog_cil_pcp` instances store fast-path space counters, stolen reservation, busy extents, and CIL item lists until push aggregation.
- `xlog_cil_alloc_shadow_bufs`, `xlog_cil_insert_format_items`, `xlog_format_start`, and `xlog_format_commit` prepare and format log item snapshots into reusable/shadow log-vector buffers.
- `xfs_cil_prepare_item` pins first-seen items, swaps current/shadow log vectors, accounts size deltas, and records the first checkpoint sequence in `li_seq`.
- `xlog_cil_insert_items` accounts CIL space, steals checkpoint/header reservation from the transaction ticket, attaches busy extents, assigns order IDs, and queues dirty items in per-CPU CIL lists.
- `xlog_cil_push_work`, `xlog_cil_push_background`, `xlog_cil_push_now`, `xlog_cil_force_seq`, and `xlog_cil_flush` drive background and explicit checkpoint pushes.
- `xlog_cil_build_lv_chain`, `xlog_cil_build_trans_hdr`, `xlog_cil_write_chain`, and `xlog_cil_write_commit_record` build and write ordered checkpoint records.
- `xlog_cil_process_committed`, `xlog_cil_committed`, and `xlog_cil_ail_insert` run iclog callbacks, insert items into the AIL, unpin items, clear busy extents, and free checkpoint resources.

## Control flow
Initialization in `xlog_cil_init` allocates the CIL, a bounded workqueue, per-CPU tracking structures, wait queues, locks, and the first empty context. After recovery, `xlog_cil_init_post_recovery` attaches a checkpoint ticket and starts the first usable sequence.

Transaction commit enters `xlog_cil_commit`. Before taking the CIL context read lock, it allocates or reuses shadow log-vector buffers so memory reclaim cannot deadlock against a push. Under the context lock, it optionally processes paired intent-done items, formats dirty transaction items into log vectors, pins first-time items, steals reservation into the checkpoint ticket, records busy extents, assigns order IDs, moves dirty items into per-CPU CIL lists, regrants or ungrants the transaction ticket, releases superblock reservations, calls item `iop_committing` callbacks, returns the checkpoint sequence, and finally calls `xlog_cil_push_background`, which drops the context lock.

Fast-path space tracking starts with per-CPU counters. When per-CPU use crosses the soft threshold, `xlog_cil_insert_pcp_aggregate` folds CPU counters into the context atomic counter and disables per-CPU space accounting for accurate hard-limit detection. If checkpoint space crosses the background threshold, `xlog_cil_push_background` queues push work; if it crosses the blocking threshold or existing waiters are present, committers sleep on `xc_push_wait` until push work switches to a new context.

Push work allocates a new context and ticket, takes the context write lock, captures the requested push sequence and stable-commit flag, wakes hard-limit waiters, aggregates per-CPU lists/counters, skips if the CIL is empty or already pushed, and adds the old context to `xc_committing`. It then builds the log-vector chain, switches `xc_ctx` to the new empty context under `xc_push_lock`, releases the context lock, sorts log vectors by transaction order, prepends a checkpoint transaction header, writes the data chain in sequence order, writes the commit record in sequence order, marks the commit iclog for flush/FUA as needed, releases the commit iclog, cleans whiteouts, and ungrants the checkpoint ticket.

Ordering is enforced by `xlog_cil_order_write`, which makes later checkpoints wait until earlier checkpoints have recorded start or commit LSNs. `xlog_cil_set_ctx_write_state` records the first start LSN, wakes start waiters, sets flush requirements for overwritten metadata, attaches the context callback to the commit iclog before exposing the commit LSN, and wakes force waiters.

When the commit iclog completes, `xlog_cil_process_committed` drains callback contexts. `xlog_cil_committed` wakes waiters during abort, calls `xlog_cil_ail_insert`, sorts and clears busy extents, removes the context from `xc_committing`, frees log vectors, optionally submits discard work for busy extents, or frees the context. `xlog_cil_ail_insert` advances the AIL head to the checkpoint commit LSN, returns log grant space, invokes item `iop_committed`, bulk-inserts normal items at the checkpoint start LSN, handles special item LSNs individually, unpins items, and aborts instead of inserting during shutdown.

Explicit force flow uses `xlog_cil_force_seq` to queue a push for a target sequence, wait for any earlier or target context to obtain a commit LSN, restart if the sequence has not yet started pushing, and return the commit LSN for the core log force path. `xlog_cil_flush` queues an asynchronous stable push for the current sequence and forces the core log if the CIL is already empty.

## Dependencies
The file depends on XFS transaction items and callbacks, log vector definitions, CIL/private log structs, AIL insertion APIs, busy extent and discard helpers, tracepoints, workqueues, per-CPU storage, spinlocks, rwsems, wait queues, list sorting, atomic/cpumask operations, and GFP_NOFS memory-allocation context control. It calls core log functions from `xfs_log.c`, especially `xlog_write`, `xlog_write_one_vec`, `xlog_state_release_iclog`, ticket grant helpers, and shutdown detection.

## Integration points
Transaction commit code uses `xlog_cil_commit` as the delayed logging path. Log force code calls `xlog_cil_force_seq`, `xlog_cil_force`, and `xlog_cil_flush` before forcing iclogs. Core iclog completion invokes `xlog_cil_process_committed` through callback lists. AIL code receives checkpointed items from `xlog_cil_ail_insert`, while busy extent and discard code receive extent lists carried by checkpoint contexts. Item implementations integrate through `iop_size`, `iop_format`, `iop_pin`, `iop_committing`, `iop_committed`, `iop_unpin`, `iop_release`, and `iop_intent`.

## Risks
The CIL depends on delicate ordering: start records, commit records, iclog callbacks, AIL insertion, and log recovery sequence order must match. Incorrect reservation stealing can produce transaction ticket underruns or checkpoint tickets without enough space for split headers and log record headers. Context switching must exclude transaction commit formatting while keeping memory allocation outside the lock to avoid reclaim deadlocks. Whiteout handling for intent/done pairs must not drop required recovery intent records from different checkpoints. Callback abort paths must wake force waiters and unpin items without inserting stale state into the AIL. Per-CPU accounting thresholds are intentionally approximate before aggregation, so changes here can affect latency, memory pinning, and log-space pressure.

## Test/build signals
Strong signals include XFS delayed logging tests, rolling transaction workloads, metadata-heavy parallel creates/unlinks/renames, reflink intent ordering, log force/fsync tests, freeze/thaw, shutdown during CIL push, low-memory reclaim stress, busy extent discard tests, and recovery after checkpoints spanning multiple iclogs. Debug builds should catch reservation underruns, sequence-order assertions, CIL empty assertions during destroy, and item callback ordering bugs.
