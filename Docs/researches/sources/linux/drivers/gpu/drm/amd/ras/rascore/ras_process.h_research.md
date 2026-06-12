# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_process.h

## Purpose
`ras_process.h` declares the asynchronous RAS event processor interface and queue payload/state structures.

## Important APIs/Data Structures
`struct ras_event_req` carries sequence number, VF index, block id, PASID, reset cause, callback data, and opaque data. `struct ras_process` holds device/thread pointers, waitqueue, atomics, FIFO, and spinlock. The API declares init, fini, direct event handling, and interrupt request enqueue.

## Control Flow
The header has no direct runtime flow. It defines the state consumed by `ras_process.c` for FIFO enqueue/dequeue and worker-thread wakeups.

## Dependencies
It relies on kernel `wait_queue_head_t`, `atomic_t`, `kfifo`, and `spinlock_t` types via the include chain.

## Integration Points
`ras_core.c` initializes/finalizes the process module. Interrupt paths enqueue `ras_event_req` instances, and the worker notifies system RAS callbacks.

## Risks
`void *pasid_fn` and `void *data` are untyped integration hooks; callers and notifier consumers must agree on their meaning. The structure is copied into a FIFO, so embedded pointers must remain valid until processing.

## Test/Build Signals
Build should catch missing kernel type declarations. Tests should validate FIFO copy semantics and lifetime assumptions for queued pointer fields.
