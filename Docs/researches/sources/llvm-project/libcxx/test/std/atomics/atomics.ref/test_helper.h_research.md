# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.ref/test_helper.h

## Purpose
This header provides shared concurrency helpers for the neighboring `std::atomic_ref` tests. It centralizes value construction, equality comparison, and reusable sequentially-consistent and acquire-release litmus-style checks.

## Important APIs/Data Structures
- `equals<T>` compares ordinary values and pointer values for helper assertions.
- `make_value<T>` creates deterministic old/new values; pointer specializations return elements of a static two-element array so pointer subtraction remains valid.
- `test_seq_cst<T>(store_op, load_op)` runs four-thread ordering checks to ensure all observers see the same order of two stores.
- `test_acquire_release<T>(store_op, load_op)` checks that writes before a release operation are visible after acquire loads in waiting threads.

## Control Flow
- The header defines templates only; it has no `main` function.
- Threaded helpers loop multiple times, create aligned objects, wrap them in `std::atomic_ref`, spawn libc++ support threads, and assert the expected ordering observations.
- When `TEST_HAS_NO_THREADS` is defined, helper bodies consume the callables without running threaded checks.

## Dependencies
- Standard headers used here: `<atomic>`, `<cassert>`, `<cmath>`, and `<vector>`, plus `<thread>` when threads are available.
- Test support dependencies: `test_macros.h` and `make_test_thread.h` when threading is enabled.

## Integration Points
- Included by many files in `test/std/atomics/atomics.ref` to avoid duplicating memory-order checks.
- The helpers accept lambdas, so individual tests can plug in `store`, `exchange`, `fetch_add`, assignment, or compare-exchange operations.
- The use of `std::atomic_ref<T>::required_alignment` ties helper storage directly to the atomic-ref alignment contract.

## Risks
- The threaded checks are probabilistic stress tests, not formal proofs of the memory model.
- Thread-disabled configurations compile the helpers but skip the strongest behavioral signal.
- Pointer values come from static storage; tests that need richer pointer arithmetic must provide their own coverage.

## Test/Build Signals
- Header-only support file; it is validated indirectly by each including `.pass.cpp` test.
- Build failures usually indicate missing includes, invalid helper assumptions for a type, or unavailable thread support guards.
- Runtime failures appear as assertions inside the helper loops.
