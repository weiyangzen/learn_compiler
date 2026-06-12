# Research: sources/linux/io_uring/io-wq.h

## Purpose
`io-wq.h` defines the public internal interface for io_uring worker queues.

## Important APIs/Data Structures
It declares `struct io_wq`, work flag bits (`IO_WQ_WORK_CANCEL`, `IO_WQ_WORK_HASHED`, `IO_WQ_WORK_UNBOUND`, `IO_WQ_WORK_CONCURRENT`, and `IO_WQ_HASH_SHIFT`), `enum io_wq_cancel`, `struct io_wq_hash`, and `struct io_wq_data`. It declares creation, enqueue, hash, cancellation, affinity, max-worker, exit, and worker-state APIs.

## Control Flow
Inline helpers include `io_wq_put_hash()`, hashed-work tests, optional scheduler hook stubs, and `io_wq_current_is_worker()`, which checks task context, `PF_IO_WORKER`, and `worker_private`.

## Dependencies
The header depends on refcount and io_uring type definitions, plus task structures supplied by included kernel headers.

## Integration Points
io_uring core uses this interface to create per-task worker queues and enqueue work. Eventfd uses `io_wq_current_is_worker()` for async-only notifications. Cancellation code uses `io_wq_cancel_cb()` and cancel result values.

## Risks
Work flag bit packing reserves high bits for hash keys; callers must not overlap new flags with `IO_WQ_HASH_SHIFT`. `io_wq_put_hash()` frees shared hash state on refcount zero, so ref ownership must be explicit. Disabled `CONFIG_IO_WQ` stubs only cover scheduler hooks, not the whole API.

## Test/Build Signals
Builds with `CONFIG_IO_WQ` validate real worker hooks; scheduler integration and io_uring blocking-operation tests validate runtime behavior.
