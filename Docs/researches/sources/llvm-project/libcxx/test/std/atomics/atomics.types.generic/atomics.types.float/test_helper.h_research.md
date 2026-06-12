# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.generic/atomics.types.float/test_helper.h

## Purpose
This header provides shared helpers for floating-point `std::atomic<T>` tests. It handles approximate comparison and reusable threaded checks for sequential consistency and acquire-release synchronization.

## Important APIs/Data Structures
- `approximately_equals<T>` compares floating-point values with a small epsilon to avoid brittle exact comparisons in helper loops.
- `test_seq_cst<T, MaybeVolatile>(store_op, load_op)` checks that observers agree on the global order of two atomic updates.
- `test_acquire_release<T, MaybeVolatile>(store_op, load_op)` checks visibility of non-atomic writes after release/acquire synchronization.
- `MaybeVolatile` lets individual tests reuse the same helper for non-volatile and volatile `std::atomic<T>` objects.

## Control Flow
- The header defines templates only and has no standalone `main`.
- Threaded helpers create atomic float/double objects, spawn libc++ support threads, spin until updates are observed, assert ordering/visibility, and join all threads.
- When `TEST_HAS_NO_THREADS` is defined, the helpers compile but skip thread creation.

## Dependencies
- Standard headers used here: `<atomic>`, `<cassert>`, `<cmath>`, and `<vector>`, plus `<thread>` when threads are enabled.
- Test support dependencies: `test_macros.h` and `make_test_thread.h` when threading is enabled.

## Integration Points
- Included by the floating-point atomic tests in `atomics.types.float`.
- Lets operation-specific tests plug store-like lambdas for `store`, `exchange`, arithmetic operators, and fetch operations.
- The volatile template parameter connects tests to the standard rule that volatile overloads only participate when the specialization is always lock-free.

## Risks
- The epsilon comparison is appropriate for helper synchronization values but does not validate every floating-point edge case such as NaN payloads or signed zero.
- Threaded checks are stress tests and can be skipped when threads are unavailable.
- Exact arithmetic checks in operation-specific files may still be target-sensitive for extended floating formats.

## Test/Build Signals
- Header-only support file; success is observed through the `.pass.cpp` tests that include it.
- Build failures usually indicate missing thread guards, invalid volatile participation, or helper template misuse.
- Runtime failures appear as assertions inside the shared helper loops.
