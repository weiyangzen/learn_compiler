# Research: sources/llvm-project/libcxx/test/std/thread/futures/futures.task/futures.task.members/ctad.static.compile.pass.cpp

## Purpose
This file documents and tests the `std::packaged_task` member or nonmember under test, covering callable ownership, future production, reset, invocation, swap, and diagnostics. It is part of the libc++ standards conformance surface for `sources/llvm-project/libcxx/test/std/thread/futures/futures.task/futures.task.members` and narrows coverage to the behavior implied by `ctad.static.compile.pass.cpp`.

## Important APIs/Data Structures
Important APIs and operations: `std::packaged_task`. Local test scaffolding/data structures: `operator`, `Except`, `Noexcept`. Representative checked expressions include `static_assert(std::is_same_v<decltype(std::packaged_task{Except{}}), std::packaged_task<int(int*, long*)>>)`, `static_assert(std::is_same_v<decltype(std::packaged_task{Noexcept{}}), std::packaged_task<int(int*, long*)>>)`.

## Control Flow
This is a compile-only positive test; control flow is mostly namespace/header inclusion plus `static_assert` checks, with no runtime harness required. Local helper entities include `operator`, `Except`, `Noexcept`, which factor repeated cases or provide callable/test objects. Several cases are also evaluated at compile time through `constexpr` helpers or `static_assert`, so the same API contract is checked before runtime.

## Dependencies
Standard headers: `<future>`, `<type_traits>`. Lit annotations constrain where it runs: `// UNSUPPORTED: no-threads`, `// UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`.

## Integration Points
Integrated into the libc++ standard-library conformance suite at its standard-clause path, so the lit test runner maps it to the corresponding C++ standard wording area. Acts as a positive compile-only test and is usually run without linking or executing a program.

## Risks
Lit feature annotations are part of the correctness boundary; changing them can accidentally run the test on unsupported dialects, platforms, or library modes. Constexpr coverage can fail independently from runtime behavior if an implementation forgets to mark the relevant operation constexpr in the required language mode. Future shared-state lifetime is easy to regress: moved-from validity, broken-promise propagation, double retrieval, and readiness at thread exit need distinct handling.

## Test/Build Signals
Test type: positive compile-only test. Signals: 2 runtime `assert` checks, 2 `static_assert` checks. Relevant lit lines: `// UNSUPPORTED: no-threads`, `// UNSUPPORTED: c++03, c++11, c++14, c++17, c++20`.
