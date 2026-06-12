# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_vector_clock.cpp

## Purpose
This file implements fixed-size vector-clock operations used for TSan happens-before tracking between threads and synchronization objects.

## Important APIs/data structures
The `VectorClock` methods implemented are constructor, `Reset`, `Acquire`, `Release`, `ReleaseStore`, assignment, `ReleaseStoreAcquire`, and `ReleaseAcquire`. Optional vectorized code uses aligned `m128` chunks when `TSAN_VECTORIZE` is enabled.

## Control flow
`Acquire` merges maximum epochs from a source clock. `Release` merges the current clock into a destination sync clock, allocating it if needed. `ReleaseStore` overwrites the destination with the current clock. `ReleaseStoreAcquire` atomically models exchange-like behavior by storing current into destination while acquiring the old destination. `ReleaseAcquire` merges both sides to the max.

## Dependencies
It depends on `tsan_vector_clock.h`, placement new, TSan allocator helpers, epoch constants, thread slot count, and optional SIMD definitions.

## Integration points
Thread create/join, mutex lock/unlock, atomics, and sync variables store or merge these clocks. `tsan_rtl_thread.cpp` uses release/acquire to transfer parent-child and join happens-before edges.

## Risks
Clocks are fixed to `kThreadSlotCount`; slot count changes affect memory and vectorization assumptions. SIMD paths require alignment supplied by `VECTOR_ALIGNED`. Destination clocks are lazily allocated and must be freed by owning sync/thread metadata.

## Test/build signals
`tsan_vector_clock_test.cpp` covers get/set and vector operations. Builds with and without `TSAN_VECTORIZE` should both pass.
