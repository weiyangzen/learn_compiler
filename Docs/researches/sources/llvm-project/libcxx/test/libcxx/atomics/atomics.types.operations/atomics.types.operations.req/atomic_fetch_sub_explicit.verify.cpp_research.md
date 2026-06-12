# Research: sources/llvm-project/libcxx/test/libcxx/atomics/atomics.types.operations/atomics.types.operations.req/atomic_fetch_sub_explicit.verify.cpp

## Purpose
Verifies that pointer overloads of `std::atomic_fetch_sub_explicit` reject unsupported pointee categories with clear compile-time diagnostics.

## Important APIs/Data Structures
Exercises volatile and non-volatile `std::atomic<T*>` for `void*`, pointer to incomplete type, function pointer, and member-function pointer. Explicit variants also pass `std::memory_order_relaxed`.

## Control Flow
Each helper function creates invalid atomic pointer objects and calls `atomic_fetch_sub_explicit`. Expected errors cover incomplete `void`, incomplete user type, forbidden function pointer arithmetic, and no matching overload for member-function pointers.

## Dependencies
Includes `<atomic>`. The file is a verify test driven by inline `expected-error` and `expected-error-re` annotations.

## Integration Points
Protects the free-function atomic pointer arithmetic API and its constraints on complete object pointer types.

## Risks
Compiler diagnostic wording is part of the contract here. It does not include a positive complete-object pointer case.

## Test/Build Signals
Clang verify must match all annotated errors for both volatile and non-volatile overload paths.
