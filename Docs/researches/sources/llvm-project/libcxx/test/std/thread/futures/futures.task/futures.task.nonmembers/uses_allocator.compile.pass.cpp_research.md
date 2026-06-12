# Research: sources/llvm-project/libcxx/test/std/thread/futures/futures.task/futures.task.nonmembers/uses_allocator.compile.pass.cpp

## Purpose
This file documents and tests the `std::packaged_task` member or nonmember under test, covering callable ownership, future production, reset, invocation, swap, and diagnostics. It is part of the libc++ standards conformance surface for `sources/llvm-project/libcxx/test/std/thread/futures/futures.task/futures.task.nonmembers` and narrows coverage to the behavior implied by `uses_allocator.compile.pass.cpp`.

## Important APIs/Data Structures
Important APIs and operations: `std::packaged_task`, `std::uses_allocator`. Local test scaffolding/data structures: `uses_allocator`, `packaged_task`, `Callable`, `Alloc`. Representative checked expressions include `static_assert((std::uses_allocator<std::packaged_task<double(int, char)>, test_allocator<int> >::value), "")`.

## Control Flow
This is a compile-only positive test; control flow is mostly namespace/header inclusion plus `static_assert` checks, with no runtime harness required. Local helper entities include `uses_allocator`, `packaged_task`, `Callable`, `Alloc`, which factor repeated cases or provide callable/test objects. Several cases are also evaluated at compile time through `constexpr` helpers or `static_assert`, so the same API contract is checked before runtime.

## Dependencies
Standard headers: `<future>`. libc++ test support: `test_macros.h`, `test_allocator.h`. Lit annotations constrain where it runs: `// UNSUPPORTED: no-threads`, `// REQUIRES: c++11 || c++14`.

## Integration Points
Integrated into the libc++ standard-library conformance suite at its standard-clause path, so the lit test runner maps it to the corresponding C++ standard wording area. Acts as a positive compile-only test and is usually run without linking or executing a program. Connects algorithm or future-state behavior to libc++ allocator test fixtures.

## Risks
Lit feature annotations are part of the correctness boundary; changing them can accidentally run the test on unsupported dialects, platforms, or library modes. Constexpr coverage can fail independently from runtime behavior if an implementation forgets to mark the relevant operation constexpr in the required language mode. Future shared-state lifetime is easy to regress: moved-from validity, broken-promise propagation, double retrieval, and readiness at thread exit need distinct handling.

## Test/Build Signals
Test type: positive compile-only test. Signals: 1 runtime `assert` checks, 1 `static_assert` checks. Relevant lit lines: `// UNSUPPORTED: no-threads`, `// REQUIRES: c++11 || c++14`.
