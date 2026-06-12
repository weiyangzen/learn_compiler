# Research: sources/linux/include/linux/iocontext.h

## Purpose
This header defines per-process block I/O context state and the `io_cq` association between an `io_context` and a request queue. It supports I/O schedulers that maintain per-context/per-queue state.

## Important APIs/Data Structures
`struct io_cq` links a `request_queue` and `io_context`, with queue and context list nodes, RCU-free storage, and flags such as `ICQ_EXITED` and `ICQ_DESTROYED`. `struct io_context` contains refcounts, active references, `ioprio`, and, under `CONFIG_BLK_ICQ`, a lock, radix tree, hint pointer, ICQ list, and release work. APIs include `put_io_context()`, `exit_io_context()`, `__copy_io()`, and inline `copy_io()`.

## Control Flow
Block code creates and manages `io_cq` objects when an elevator requests ICQ storage. Requests hold references to the associated `io_context` while using ICQ state. Process fork uses `copy_io()` only when the current task has an I/O context, and exit uses `exit_io_context()` to tear down state. Disabled block builds return no-op or success stubs.

## Dependencies
The header depends on radix trees, RCU, and workqueues. It references request queues and task structs by pointer and compiles substantial ICQ state only with `CONFIG_BLK_ICQ`; public operations depend on `CONFIG_BLOCK`.

## Integration Points
Block elevators use ICQ tail allocation for scheduler-private per-context/per-queue data. `ioprio.h` reads `io_context->ioprio`. Task fork and exit code uses the copy and exit helpers.

## Risks
The comments document strict locking: ioc lock nests inside queue lock, and ICQ lifetime is RCU managed but not separately refcounted. Elevators must not create or destroy ICQs directly. Using lookup results after releasing the queue lock risks use-after-free.

## Test/Build Signals
Build signals include `CONFIG_BLOCK` and `CONFIG_BLK_ICQ` variants. Runtime tests should cover scheduler ICQ allocation/destruction, process fork/exit with shared I/O contexts, priority inheritance, and RCU lifetime under queue teardown.
