# Research: sources/llvm-project/libcxx/test/libcxx/atomics/atomics.ref/store.verify.cpp

## Purpose
Verifies compile-time diagnostics for invalid `std::atomic_ref<int>::store` memory-order arguments where libc++ can use `diagnose_if`.

## Important APIs/Data Structures
Uses `std::atomic_ref`, `std::memory_order`, and `expected-warning` annotations. The test type is `int`.

## Control Flow
Function `test` creates an `int`, binds a const atomic_ref, calls `store` with valid orders (relaxed, release, seq_cst), then with invalid orders (consume, acquire, acq_rel) annotated as expected warnings.

## Dependencies
Requires `diagnose-if-support` and excludes pre-C++20 modes. Includes only `<atomic>`.

## Integration Points
Guards libc++ declaration attributes and overload constraints for `atomic_ref::store` before runtime hardening is involved.

## Risks
Only constant memory-order expressions are diagnosed. The test does not cover all types or dynamic memory-order values.

## Test/Build Signals
Clang verify is the signal: invalid calls must emit `memory order argument to atomic operation is invalid`, while valid calls must stay warning-free.
