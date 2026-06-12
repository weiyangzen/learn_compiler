# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_sync.h

## Purpose
This header declares TSan synchronization-object metadata and the meta map that associates application addresses with heap blocks and sync variables.

## Important APIs/data structures
It defines `MutexFlags`, `SyncVar`, and `MetaMap`. `SyncVar` stores address, mutex, creation stack, owner tid, last-lock fast state, recursion, flags, deadlock detector node, read clock, and write clock. `MetaMap` exposes block allocation/free, sync lookup/creation, memory movement, clock reset, idle flushing, and memory statistics.

## Control flow
Users call `GetSyncOrCreate` for mutex/atomic operations and `GetSyncIfExists` when lookup must not allocate. Allocator paths call `AllocBlock`, `FreeBlock`, or `ResetRange`. Sync flags are updated atomically and creation flags are preserved once set.

## Dependencies
It depends on sanitizer atomics/common utilities, deadlock detector interfaces, dense slab allocation, `tsan_shadow.h`, and `tsan_vector_clock.h`.

## Integration points
This is a central internal header for mutex interceptors, allocator metadata, race report location construction, and deadlock detection.

## Risks
`MutexFlags` must match public `__tsan_mutex_*` flags in `tsan_interface.h`. Misusing `GetSyncOrCreate` without slot locking violates implementation assumptions. The header exposes raw `VectorClock *` fields that require explicit freeing/reset.

## Test/build signals
`tsan_sync_test.cpp`, `tsan_mutex.cpp`, and allocator tests cover behavior. Compile-time integration catches public/private flag mismatches only indirectly, so interface changes need review.
