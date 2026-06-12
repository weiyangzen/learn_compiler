# Research: sources/linux/drivers/md/dm-vdo/funnel-workqueue.h

## Purpose
`funnel-workqueue.h` declares the common VDO workqueue interface used to run asynchronous `vdo_completion` callbacks on dedicated kernel threads.

## Important APIs/Data Structures
- `MAX_VDO_WORK_QUEUE_NAME_LEN` mirrors `TASK_COMM_LEN`.
- `struct vdo_work_queue_type` provides optional `start`/`finish` hooks plus maximum and default completion priorities.
- Opaque types include `struct vdo_completion`, `struct vdo_thread`, and `struct vdo_work_queue`.
- APIs cover creation, enqueue, finish/free, diagnostics, current-thread lookup, owner lookup, private-data lookup, and queue-type matching.

## Control Flow
The header defines a lifecycle in which callers create a queue with a thread count and optional per-thread private contexts, enqueue prepared completions, finish the queue before freeing it, and use diagnostics/thread-local helpers from worker contexts.

## Dependencies
It depends on Linux scheduler constants and local VDO type definitions for completion priority and thread identifiers.

## Integration Points
This is the queue abstraction consumed by VDO subsystems such as flushing and IO paths. `flush.h` includes it because flush processing is completion-driven. Queue type definitions elsewhere supply priority bounds and worker hooks.

## Risks
- Callers must not enqueue after `vdo_finish_work_queue()` begins; the implementation documents that assumption.
- Priority values must fit the queue type's declared range.
- Private-data access only works from VDO workqueue threads and returns null otherwise.

## Test/Build Signals
Build coverage should ensure all queue users include this header rather than depending on implementation structs. Runtime tests should verify single-thread and multi-thread creation, completion enqueueing, and clean finish/free ordering.
