# Research: sources/linux/block/kyber-iosched.c

## Purpose
This file implements the Kyber multi-queue I/O scheduler. Kyber tries to control latency by dividing requests into scheduling domains, limiting the number of in-flight requests per domain with token pools, and dynamically resizing those pools based on observed latency histograms.

## Important APIs/Data Structures
- Scheduling domains are the `KYBER_READ`, `KYBER_WRITE`, `KYBER_DISCARD`, and `KYBER_OTHER` classes selected by `kyber_sched_domain()`.
- `struct kyber_queue_data` owns device-wide token queues, latency targets, per-cpu latency histograms, and the timer that periodically adjusts depth.
- `struct kyber_hctx_data` owns per-hardware-queue pending lists, per-context queues, wake entries, and batching state.
- `struct kyber_ctx_queue` stores per-software-context request lists so merges can happen before requests are flushed into hctx dispatch lists.
- The registered `elevator_type kyber_sched` hooks into blk-mq through callbacks such as `dispatch_request`, `insert_requests`, `bio_merge`, `completed_request`, and `depth_updated`.

## Control Flow
- Initialization allocates `kyber_queue_data`, per-hctx scheduling state, token bitmaps, and debug/sysfs exposure.
- Inserted requests are classified by domain and parked on per-context lists; domain bitmaps mark which contexts have pending work.
- Dispatch first tries to continue a current batch, otherwise rotates domains and attempts to acquire a domain token before flushing pending context queues into an hctx dispatch list.
- Completion records total and device I/O latency into per-cpu histograms and arms the adjustment timer.
- `kyber_timer_fn()` aggregates histograms, computes p90/p99 buckets, detects congestion, and shrinks or grows per-domain token depths accordingly.

## Dependencies
- Depends on blk-mq scheduler hooks, `sbitmap` and `sbitmap_queue` token infrastructure, block tracepoints, and optional debugfs support.
- Includes local elevator and blk-mq headers for queue manipulation and request display helpers.

## Integration Points
- Registered through `elv_register()` as the `"kyber"` scheduler and selected by blk-mq queues that support schedulers.
- Uses request I/O flags to classify traffic and relies on generic blk-mq dispatch loops to call into it.
- Exposes tuning through sysfs latency target attributes and detailed state through debugfs when enabled.

## Risks
- Correctness depends on the interaction between token acquisition, wait-queue wakeups, context-list flushing, and request completion; races here can stall dispatch.
- The scheduler is intentionally adaptive, so bad histogram math or wrong bucket reset behavior can lead to oscillation or chronic underutilization.
- Merge behavior depends on keeping requests in per-context queues until dispatch tokens are available.

## Test/Build Signals
- Build signals include debugfs optional paths and tracepoint generation from `trace/events/kyber.h`.
- High-value runtime tests are mixed read/write latency workloads, depth retuning under congestion, request merging while throttled, and wakeup behavior when tokens free up.
