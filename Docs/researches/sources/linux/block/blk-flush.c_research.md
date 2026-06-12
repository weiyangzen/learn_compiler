# Research: sources/linux/block/blk-flush.c

## Purpose
`blk-flush.c` implements the block-layer state machine that turns `REQ_PREFLUSH` and `REQ_FUA` semantics into the actual sequence required by each device. It handles the synthetic `REQ_OP_FLUSH` requests, request double-buffering, and sequencing rules that let multiple flush-sensitive writes share flush operations safely.

## Important APIs And Data Structures
- `struct blk_flush_queue`: per-hardware-context flush state with two pending/running request lists, a synthetic flush request, in-flight counters, and a spinlock.
- Sequence bits: `REQ_FSEQ_PREFLUSH`, `REQ_FSEQ_DATA`, `REQ_FSEQ_POSTFLUSH`, `REQ_FSEQ_DONE`.
- Core APIs: `blk_insert_flush()`, `blkdev_issue_flush()`, `blk_alloc_flush_queue()`, `blk_free_flush_queue()`, `blk_mq_hctx_set_fq_lock_class()`.
- Internal control helpers: `blk_flush_complete_seq()`, `blk_kick_flush()`, `flush_end_io()`, `mq_flush_data_end_io()`, `blk_rq_init_flush()`, `blk_flush_restore_request()`.

## Control Flow
`blk_insert_flush()` is the entry point for requests carrying PREFLUSH or FUA semantics. It examines whether the request has data, whether the queue advertises writeback cache, and whether hardware supports FUA. From that it builds a policy mask describing which of PREFLUSH, DATA, and POSTFLUSH are required, rewrites driver-facing flags accordingly, and then either completes the request immediately, lets it run as a normal data request, or initializes flush sequencing and feeds it into the flush state machine.

`blk_flush_complete_seq()` advances a request after one phase finishes. Depending on the next required phase, it either places the request on the pending flush queue, requeues it for data dispatch, or restores the request and ends it normally. Every advancement re-evaluates whether a synthetic flush should now be issued.

`blk_kick_flush()` enforces the top-of-file rules: only one flush in flight, defer flushes while data phases are active unless a timeout expires, then clone enough execution context from the first waiting request to issue a synthetic `REQ_OP_FLUSH` request. When that request completes, `flush_end_io()` toggles the double buffer, propagates status, and advances all requests that were waiting on that flush. Data completion for requests that still need a postflush runs through `mq_flush_data_end_io()`, which decrements `flush_data_in_flight` and re-enters the same sequencing logic.

## Dependencies
- blk-mq request lifecycle, tags, requeue lists, and scheduler restart logic.
- Queue write-cache and FUA capability bits from queue limits/features.
- Partition stats for flush accounting.

## Integration Points
- Low-level queue dispatch paths call `blk_insert_flush()` before treating a request as ordinary data.
- `blk-core.c` filters raw flush bios early, while this file turns those semantics into synthetic requests at the request layer.
- Drivers allocate and own `blk_flush_queue` instances as part of hardware context setup.

## Risks
- The state machine is intentionally nontrivial; sequence bit mistakes can double-complete requests or skip the second bio completion required for flush sequences with data.
- The synthetic flush request borrows tag/context information from another request; lifetime mistakes there would cause tag corruption.
- The starvation timeout is policy-sensitive. Changing it can regress either latency or throughput under mixed FUA/PREFLUSH workloads.
- Requests in this path must remain single-bio; merging assumptions are explicit and fragile.

## Test/Build Signals
- Build signals: only meaningful for blk-mq queues with flush support, but logic also has scheduler/no-scheduler branches.
- Runtime signals: `BUG_ON` and `WARN_ON` checks guard impossible sequence states and tag expectations.
- Regression tests should cover no-cache devices, FUA-supported vs postflush-required devices, flush-only requests, mixed flush/data concurrency, and timeout-driven wakeup of pending flushes.
