# Research: sources/linux/drivers/md/dm-vdo/thread-utils.h

## Purpose
`thread-utils.h` declares VDO's small thread abstraction over Linux kthreads.

## Important APIs/Data Structures
It forward-declares opaque `struct thread` and exposes `vdo_initialize_threads_mutex()`, `vdo_create_thread(void (*thread_function)(void *), void *thread_data, const char *name, struct thread **new_thread)`, and `vdo_join_threads(struct thread *thread)`.

## Control Flow
The header has no executable flow. Callers initialize the mutex during subsystem setup, create a worker with a callback and name, then join the returned thread wrapper after the callback exits.

## Dependencies
It includes `<linux/atomic.h>` for kernel annotations/types used in this area, though the visible declarations mainly rely on C function pointers and the opaque thread type.

## Integration Points
Worker-owning VDO subsystems include this header to start and join background work without directly depending on Linux kthread details.

## Risks
The API does not expose cancellation or stop requests; lifecycle must be coordinated by the caller's worker function. `vdo_create_thread()` returns VDO status or kernel error values, so callers must not assume only one error namespace.

## Test/Build Signals
Compile checks should verify callback signatures. Runtime tests should validate create/join lifecycle and error propagation from failed thread creation.
