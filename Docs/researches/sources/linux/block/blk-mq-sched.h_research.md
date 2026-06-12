# Research: sources/linux/block/blk-mq-sched.h

## Purpose
This header declares the blk-mq scheduler framework interface and hosts a set of small inline helpers used throughout the block layer. It provides the type-level contract between generic mq code and elevator implementations.

## Important APIs/Data Structures
The header exposes dispatch, merge, init, and teardown functions such as `blk_mq_sched_dispatch_requests()`, `blk_mq_init_sched()`, `blk_mq_exit_sched()`, `blk_mq_alloc_sched_tags()`, and the batch resource helpers. It also defines `MAX_SCHED_RQ` and several inline utilities: `blk_mq_alloc_sched_data()`, `blk_mq_sched_restart()`, `bio_mergeable()`, `blk_mq_sched_allow_merge()`, `blk_mq_sched_completed_request()`, `blk_mq_sched_requeue_request()`, `blk_mq_sched_has_work()`, `blk_mq_set_min_shallow_depth()`, and `blk_mq_is_sync_read()`.

## Control Flow
Most runtime flow comes from the inlines. They conditionally call elevator callbacks only when a request or queue is actually scheduler-managed, which keeps generic call sites small and avoids repeated null or flag checks elsewhere. The non-inline declarations describe the heavier lifecycle and dispatch routines implemented in `blk-mq-sched.c`.

## Dependencies
The header depends on `elevator.h` and `blk-mq.h` types, along with scheduler callback conventions exposed through `struct elevator_type`. It assumes callers understand request flags such as `RQF_USE_SCHED` and hctx state bits like `BLK_MQ_S_SCHED_RESTART`.

## Integration Points
This file is included by blk-mq core, merge logic, tag allocation, and scheduler code. The inline helpers are the common integration points used whenever the core needs to consult scheduler policy about merges, completions, requeues, or restart needs without hard-coding knowledge of any specific elevator.

## Risks
Because many helpers are inline and widely used, semantic changes here immediately affect a broad slice of the block layer. The header also encodes subtle policy gates, such as only invoking callbacks when `RQF_USE_SCHED` is set, so mismatched flag handling elsewhere can silently bypass scheduler behavior.

## Test/Build Signals
Build signals are broad compilation success for blk-mq users and correct linkage of the out-of-line functions. Runtime signals are indirect: scheduler callbacks should fire only for scheduler-owned requests, mergeability checks should respect `REQ_NOMERGE_FLAGS`, and hctx restart logic should wake queues when `BLK_MQ_S_SCHED_RESTART` is set.
