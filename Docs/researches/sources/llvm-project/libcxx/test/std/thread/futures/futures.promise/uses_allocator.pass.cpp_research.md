# Research: sources/llvm-project/libcxx/test/std/thread/futures/futures.promise/uses_allocator.pass.cpp

## Purpose
This file documents and tests the `std::promise` member under test and its shared-state, allocator, move, value, exception, and thread-exit semantics. It is part of the libc++ standards conformance surface for `sources/llvm-project/libcxx/test/std/thread/futures/futures.promise` and narrows coverage to the behavior implied by `uses_allocator.pass.cpp`.

## Important APIs/Data Structures
Important APIs and operations: `std::promise`, `std::uses_allocator`. Local test scaffolding/data structures: `main`, `uses_allocator`, `promise`, `R`, `Alloc`. Representative checked expressions include `static_assert((std::uses_allocator<std::promise<int>, test_allocator<int> >::value), "")`, `static_assert((std::uses_allocator<std::promise<int&>, test_allocator<int> >::value), "")`, `static_assert((std::uses_allocator<std::promise<void>, test_allocator<void> >::value), "")`.

## Control Flow
The runtime path enters `main`, constructs the library object under test, drives a small set of deterministic operations, and validates the resulting values with assertions. Local helper entities include `main`, `uses_allocator`, `promise`, `R`, `Alloc`, which factor repeated cases or provide callable/test objects. Several cases are also evaluated at compile time through `constexpr` helpers or `static_assert`, so the same API contract is checked before runtime.

## Dependencies
Standard headers: `<future>`. libc++ test support: `test_macros.h`, `test_allocator.h`. Lit annotations constrain where it runs: `// UNSUPPORTED: no-threads`.

## Integration Points
Integrated into the libc++ standard-library conformance suite at its standard-clause path, so the lit test runner maps it to the corresponding C++ standard wording area. Acts as a runtime pass test whose process exit status reflects assertion success. Connects algorithm or future-state behavior to libc++ allocator test fixtures.

## Risks
Lit feature annotations are part of the correctness boundary; changing them can accidentally run the test on unsupported dialects, platforms, or library modes. Constexpr coverage can fail independently from runtime behavior if an implementation forgets to mark the relevant operation constexpr in the required language mode. Future shared-state lifetime is easy to regress: moved-from validity, broken-promise propagation, double retrieval, and readiness at thread exit need distinct handling.

## Test/Build Signals
Test type: runtime pass test. Signals: 3 runtime `assert` checks, 3 `static_assert` checks. Relevant lit lines: `// UNSUPPORTED: no-threads`.
