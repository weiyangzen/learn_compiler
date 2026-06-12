# Research: sources/llvm-project/libcxx/test/libcxx/atomics/atomics.ref/compare_exchange_strong.verify.cpp

## Purpose
Verifies compile-time diagnostics for invalid `std::atomic_ref<int>::compare_exchange_strong` memory-order arguments where libc++ can use `diagnose_if`.

## Important APIs/Data Structures
Uses `std::atomic_ref`, `std::memory_order`, and `expected-warning` annotations. The test type is `int`.

## Control Flow
Function `test` creates an `int`, binds a const atomic_ref, calls `compare_exchange_strong` with valid orders (relaxed, consume, acquire, seq_cst failure orders), then with invalid orders (release and acq_rel failure orders) annotated as expected warnings.

## Dependencies
Requires `diagnose-if-support` and excludes pre-C++20 modes. Includes only `<atomic>`.

## Integration Points
Guards libc++ declaration attributes and overload constraints for `atomic_ref::compare_exchange_strong` before runtime hardening is involved.

## Risks
Only constant memory-order expressions are diagnosed. The test does not cover all types or dynamic memory-order values.

## Test/Build Signals
Clang verify is the signal: invalid calls must emit `memory order argument to atomic operation is invalid`, while valid calls must stay warning-free.
