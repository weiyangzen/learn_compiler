# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/unit/tsan_vector_clock_test.cpp

## Purpose
This file tests `VectorClock` get/set and merge operations.

## Important APIs/data structures
It uses `VectorClock`, `Sid`, `Epoch`, and operations `Set`, `Get`, `Acquire`, `Release`, `ReleaseStore`, `ReleaseStoreAcquire`, and `ReleaseAcquire`.

## Control flow
Tests initialize clocks, set per-slot epochs, merge clocks through acquire/release variants, and assert resulting epochs in each clock. The vector operation test validates both destination and source-side effects for combined operations.

## Dependencies
It depends on `tsan_vector_clock.h`, `tsan_rtl.h`, and gtest.

## Integration points
Vector clocks drive happens-before tracking for threads, mutexes, atomics, and joins.

## Risks
Merge semantics differ among release/acquire variants; tests must encode the intended ownership and overwrite behavior. SIMD and scalar implementations should produce identical results.

## Test/build signals
Passing vector clock tests indicates clock merge semantics are intact.
