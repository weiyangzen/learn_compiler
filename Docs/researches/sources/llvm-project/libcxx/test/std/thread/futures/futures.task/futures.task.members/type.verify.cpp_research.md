# Research: sources/llvm-project/libcxx/test/std/thread/futures/futures.task/futures.task.members/type.verify.cpp

## Purpose
This file documents and tests the `std::packaged_task` member or nonmember under test, covering callable ownership, future production, reset, invocation, swap, and diagnostics. It is part of the libc++ standards conformance surface for `sources/llvm-project/libcxx/test/std/thread/futures/futures.task/futures.task.members` and narrows coverage to the behavior implied by `type.verify.cpp`.

## Important APIs/Data Structures
Important APIs and operations: `std::packaged_task`. Local test scaffolding/data structures: `A`. Representative expected diagnostics include `using RA = std::packaged_task<A(int, char)>::result_type; // expected-error {{no type named 'result_type'}}`, `using RV = std::packaged_task<void(int, char)>::result_type; // expected-error {{no type named 'result_type'}}`.

## Control Flow
This is a negative compile test: the interesting behavior is expressed as ill-formed code and `expected-error`/`expected-note` comments rather than runtime execution. Local helper entities include `A`, which factor repeated cases or provide callable/test objects.

## Dependencies
Standard headers: `<future>`. Lit annotations constrain where it runs: `// UNSUPPORTED: no-threads`, `// UNSUPPORTED: c++03`.

## Integration Points
Integrated into the libc++ standard-library conformance suite at its standard-clause path, so the lit test runner maps it to the corresponding C++ standard wording area. Uses clang verify-style diagnostics; expected diagnostics are part of the test contract and must track compiler wording patterns used by libc++ tests.

## Risks
Lit feature annotations are part of the correctness boundary; changing them can accidentally run the test on unsupported dialects, platforms, or library modes. Future shared-state lifetime is easy to regress: moved-from validity, broken-promise propagation, double retrieval, and readiness at thread exit need distinct handling. Diagnostic tests can become brittle when overload resolution or compiler diagnostic text changes, even if the library contract remains correct.

## Test/Build Signals
Test type: negative verify compile test. Signals: 2 visible expected diagnostic comments. Relevant lit lines: `// UNSUPPORTED: no-threads`, `// UNSUPPORTED: c++03`.
