# Research: sources/linux/drivers/md/dm-vdo/indexer/funnel-requestqueue.h

## Purpose
`funnel-requestqueue.h` declares the UDS request queue abstraction used to feed `struct uds_request` objects to a worker callback.

## Important APIs/Data Structures
- `struct uds_request_queue` is opaque.
- `uds_request_queue_processor_fn` is the callback type invoked for each dequeued request.
- APIs are `uds_make_request_queue()`, `uds_request_queue_enqueue()`, and `uds_request_queue_finish()`.

## Control Flow
Callers create a queue with a name and processor, enqueue requests as work arrives or is retried, and finish the queue to stop the worker and drain remaining requests.

## Dependencies
The header includes `indexer.h` for `struct uds_request`. The implementation binds that request type to the funnel-queue link and request flags.

## Integration Points
Indexer request-processing code uses this header without seeing worker internals. The queue abstracts batching, dormancy, retry routing, and thread management.

## Risks
- The lifecycle implies no enqueue after finish.
- The processor callback must be safe to call from the queue's worker thread and must handle retry semantics established on the request object.
- Since the queue object is opaque, diagnostics depend on implementation logging rather than caller inspection.

## Test/Build Signals
Build signals include callback signature compatibility and all users honoring `__must_check` creation. Tests should validate callback invocation and finish draining through the public API.
