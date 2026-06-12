# Research: sources/linux/drivers/md/dm-vdo/indexer/funnel-requestqueue.c

## Purpose
`funnel-requestqueue.c` implements a UDS request worker queue that batches incoming requests using funnel queues. It balances latency and CPU wakeups with an adaptive wait period and supports retry requests with best-effort priority over new requests.

## Important APIs/Data Structures
- Private `struct uds_request_queue` owns a wait head, processor callback, main and retry funnel queues, worker thread, lifecycle flags, and a dormant flag.
- `uds_make_request_queue()` allocates queues and starts the worker thread.
- `uds_request_queue_enqueue()` places requests on main or retry queues and wakes the worker for dormant or unbatched requests.
- `uds_request_queue_finish()` stops enqueue acceptance, wakes/joins the worker, drains remaining requests, and frees resources.
- Worker tuning constants define default/min/max wait time and target batch sizes.

## Control Flow
The worker repeatedly waits for a request using either a timeout or dormant wait. It polls retry first, then main. When requests arrive, it invokes the processor callback. If it waited and the completed batch is too small, it increases wait time and may enter dormant mode; if the batch is too large, it decreases wait time. On finish, `running` becomes false with a write barrier, the worker exits its main loop, applies a read barrier, and drains any remaining queued requests before shutdown.

## Dependencies
The implementation uses Linux atomics, compiler read/write-once helpers, wait queues, high-resolution timeout conversion, and local funnel queues, logging, allocation, and thread utilities. It depends on `struct uds_request` fields from `indexer.h`: `queue_link`, `requeued`, and `unbatched`.

## Integration Points
Higher-level UDS indexing zones can enqueue requests without taking a global lock. The processor callback is the boundary to actual request handling. The shared `funnel-queue` implementation provides multi-producer/single-consumer safety for both main and retry streams.

## Risks
- Retry-before-main ordering is a hint, not a strict guarantee, due to funnel queue transition states.
- Lost-wakeup avoidance depends on the `dormant` flag, waitqueue barriers, and funnel queue `xchg()` ordering.
- Enqueue after finish is not supported by the lifecycle contract.
- Adaptive batching may add up to the configured timeout of latency under light load before dormancy.

## Test/Build Signals
Tests should cover normal enqueue/process, retry prioritization, unbatched wakeups, dormant wakeups, finish with queued work, and adaptive wait changes under small/large batches. Build signals include valid `uds_request` layout and thread utility linkage.
