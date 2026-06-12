# Research: sources/linux/block/blk-mq.c

## Purpose
Implements the Linux block multiqueue core. This file owns the request lifecycle for blk-mq queues: queue freeze/unfreeze, bio submission, request allocation and dispatch, completion, timeout handling, polling, queue creation and destruction, hardware-context management, and global blk-mq initialization.

## Important APIs/data structures
Key entry points include `blk_mq_submit_bio()`, `blk_mq_start_request()`, `blk_mq_end_request()`, `blk_mq_complete_request()`, `blk_mq_dispatch_rq_list()`, `blk_mq_run_hw_queue()`, `blk_mq_run_hw_queues()`, `blk_mq_alloc_queue()`, `blk_mq_destroy_queue()`, `blk_mq_alloc_tag_set()`, `blk_mq_free_tag_set()`, `blk_mq_poll()`, and `blk_rq_poll()`. Important internal state includes `struct request_queue`, `struct blk_mq_hw_ctx`, `struct blk_mq_ctx`, `struct blk_mq_tag_set`, tag maps, per-CPU completion lists (`blk_cpu_done`), freeze state (`mq_freeze_depth`, `q_usage_counter`), and requeue/timeout work items.

## Control flow
The submission path starts in `blk_mq_submit_bio()`: it gets queue access, validates alignment and polling support, splits bios to queue limits, prepares integrity state, tries merge and zone-plug paths, allocates or reuses a request, tracks rq-qos, converts the bio into a request, acquires crypto state, and either plugs, inserts for scheduled dispatch, or issues directly. Dispatch converges in `blk_mq_dispatch_rq_list()`, which prepares requests, calls the driver `->queue_rq()` method, and handles `BLK_STS_RESOURCE` / `BLK_STS_DEV_RESOURCE` by requeueing and scheduling a rerun. Start/completion is split between `blk_mq_start_request()` and `blk_mq_end_request()` / `__blk_mq_end_request()`: start timestamps and arms timeouts, completion updates bios and accounting, notifies rq-qos, releases crypto/tag/PM state, and may redirect completion through softirq or remote IPI. Timeout work scans in-flight tags, detects expired requests, invokes driver `->timeout()`, and rearms the rolling timer. Queue lifecycle flows through `blk_mq_alloc_tag_set()` -> `blk_mq_alloc_queue()` / `blk_mq_init_allocated_queue()` for construction and `blk_mq_destroy_queue()` / `blk_mq_exit_queue()` / `blk_mq_release()` for teardown. Global setup happens in `blk_mq_init()` via `subsys_initcall()`.

## Dependencies
Depends heavily on `linux/blkdev.h`, `linux/blk-crypto.h`, `linux/blk-integrity.h`, workqueues, softirq, CPU hotplug, per-cpu refs, and tracing. Internally it integrates with `blk-pm.h`, `blk-stat.h`, `blk-mq-debugfs.h`, `blk-mq-sched.h`, and `blk-rq-qos.h`. Driver-facing behavior relies on `struct blk_mq_ops` callbacks such as `queue_rq`, `complete`, `timeout`, `poll`, and optional queue mapping hooks.

## Integration points
This is the center of blk-mq integration for block drivers, elevators, rq-qos policies, zone write plugging, PM, crypto, integrity, sysfs/debugfs setup, and partition statistics. `blk-settings.c` shapes queue limits consulted during submission. `blk-sysfs.c` exposes queue attributes that eventually feed queue depth and topology updates handled here. Stacking drivers use helpers like `blk_insert_cloned_request()`. Any block driver using modern request queues reaches this file through `blk_mq_alloc_tag_set()` and `blk_mq_alloc_queue()`.

## Risks
The file is concurrency-heavy: queue freeze versus timeout scanning, dispatch reruns versus requeue lists, completion redirection across CPUs, and hardware-context hotplug updates all rely on careful lock/refcount ordering. Misusing `q_usage_counter`, tag ownership, or rerun conditions can deadlock or strand requests. Limit validation is intentionally elsewhere, so callers that bypass normal setup can feed invalid geometry into submission paths. Completion must release crypto, PM, and tags in the right order to avoid leaks or use-after-free.

## Test/build signals
Build signals include many exported symbols used by block drivers and the `subsys_initcall(blk_mq_init)` registration. Runtime confidence comes from successful queue bring-up, request dispatch/completion, timeout recovery, polling, CPU hotplug behavior, and sysfs-driven queue updates across blk-mq users. There are no dedicated tests in this file, so practical coverage is broad kernel build coverage plus end-to-end storage I/O behavior.
