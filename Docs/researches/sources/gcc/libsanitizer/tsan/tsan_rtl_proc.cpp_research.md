# Research: sources/gcc/libsanitizer/tsan/tsan_rtl_proc.cpp

## Purpose
This file implements the lifecycle of `Processor` objects, the runtime abstraction for physical execution resources that carry allocator caches and deadlock-detector physical-thread state.

## Important APIs/data structures
- `ProcCreate` allocates zeroed storage, placement-news a `Processor`, starts allocator-proc bookkeeping, and optionally creates a deadlock-detector physical thread.
- `ProcDestroy` finishes allocator-proc bookkeeping, notifies the meta map that the processor is idle, destroys deadlock-detector state, runs the destructor, and frees the storage.
- `ProcWire` attaches a `Processor` to a `ThreadState`.
- `ProcUnwire` detaches a `Processor` from a `ThreadState`.

## Control flow
Processor objects are created during runtime initialization and for special platform-created worker threads. Once created, a processor is wired to a thread, used while that thread handles events, and later unwired and destroyed when no longer needed. The code is intentionally small because ownership and invariants are enforced with `CHECK_EQ` assertions rather than complex state transitions.

## Dependencies
The file depends on placement new, internal allocation helpers, `tsan_rtl.h`, `tsan_mman.h`, and flags/common options for whether deadlock detection is enabled.

## Integration points
`tsan_rtl.cpp` creates and wires the initial processor during `Initialize`. Apple GCD-worker support in `tsan_platform_mac.cpp` also creates and wires processors for threads that appear outside normal `pthread_create` interception. `Processor` fields declared in `tsan_rtl.h` are consumed by allocator, meta-map, and deadlock-detector code elsewhere.

## Risks
The logic is simple but central. A stale wire/unwire relationship would corrupt per-thread allocator caches or deadlock-detector attribution. Because processors are shared runtime resources rather than user-visible threads, misuse here can surface later as subtle bookkeeping corruption instead of immediate functional failure.

## Test/build signals
The `CHECK_EQ` ownership assertions are the primary runtime validation. Build behavior changes under `SANITIZER_GO` and `common_flags()->detect_deadlocks`, so tests that exercise allocator-proc setup and deadlock detection are the clearest signals that this layer is wired correctly.
