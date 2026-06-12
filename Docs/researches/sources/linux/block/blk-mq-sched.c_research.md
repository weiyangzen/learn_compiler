# Research: sources/linux/block/blk-mq-sched.c

## Purpose
This file implements the blk-mq scheduler framework around request dispatch, merge assistance, scheduler resource allocation, and scheduler-specific debugfs registration. It is the glue between generic blk-mq hardware queues and elevator implementations.

## Important APIs/Data Structures
Key public entry points are `blk_mq_sched_dispatch_requests()`, `blk_mq_sched_mark_restart_hctx()`, `blk_mq_sched_bio_merge()`, `blk_mq_sched_try_insert_merge()`, `blk_mq_alloc_sched_tags()`, `blk_mq_alloc_sched_res()`, `blk_mq_init_sched()`, `blk_mq_sched_free_rqs()`, and `blk_mq_exit_sched()`. Important framework objects include `struct elevator_queue`, `struct elevator_resources`, `struct elevator_tags`, and per-queue scheduler tag pointers such as `hctx->sched_tags` or `q->sched_shared_tags`.

## Control Flow
Dispatch starts in `blk_mq_sched_dispatch_requests()`, which refuses work on stopped or quiesced queues and then enters `__blk_mq_sched_dispatch_requests()`. That path first drains the hctx dispatch list, marking restart state if residual work remains, and only then decides whether to ask the elevator for requests (`blk_mq_do_dispatch_sched()`), round-robin through software contexts (`blk_mq_do_dispatch_ctx()`), or flush busy contexts directly when no elevator is present. The scheduler side also provides merge hooks: `blk_mq_sched_bio_merge()` tries elevator-specific or per-context list merges before request allocation, while `blk_mq_sched_try_insert_merge()` lets elevators collapse freshly built requests. Initialization allocates scheduler tag maps and private scheduler data, wires them into each hctx, invokes elevator init callbacks, and later frees everything in symmetric teardown helpers.

## Dependencies
The framework depends on blk-mq core dispatch functions, dispatch-budget accounting, list sorting, elevator callback tables, blk-mq debugfs helpers, and tag-management code. It also assumes scheduler switching is synchronized through queue and tag-set locks, especially in the batch allocation/free paths for dynamic `nr_hw_queues` updates.

## Integration Points
Every mq-capable elevator uses this file as its lifecycle and dispatch host. The core request queue uses it to determine whether work comes from an elevator or directly from software contexts, while the tag allocator and debugfs layers rely on its scheduler tag and registration hooks. Scheduler implementations plug in via `elevator_type->ops`.

## Risks
Dispatch fairness and starvation avoidance depend on several subtle restart paths, especially the `-EAGAIN` convention used when a non-empty dispatch list must be revisited to avoid starving flushes. Resource lifetimes are also delicate: shared versus per-hctx scheduler tags are handled differently, and failure during init must unwind both scheduler-private data and allocated request maps. Incorrect lock assumptions during elevator changes could race queue reconfiguration or leave stale scheduler pointers installed.

## Test/Build Signals
Build signals are successful export of the scheduler framework helpers and clean linkage against elevator, debugfs, and tag-management code. Runtime signals include proper request dispatch from elevators and software contexts, functioning scheduler merges, correct creation of scheduler debugfs directories, and clean scheduler switch or queue teardown without leaked tags or requests.
