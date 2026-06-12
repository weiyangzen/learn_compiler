# Research: sources/llvm-project/libcxx/test/std/thread/futures/futures.task/futures.task.members/ctor1.verify.cpp

## Purpose
This file documents and tests the `std::packaged_task` member or nonmember under test, covering callable ownership, future production, reset, invocation, swap, and diagnostics. It is part of the libc++ standards conformance surface for `sources/llvm-project/libcxx/test/std/thread/futures/futures.task/futures.task.members` and narrows coverage to the behavior implied by `ctor1.verify.cpp`.

## Important APIs/Data Structures
Important APIs and operations: `std::packaged_task`. Local test scaffolding/data structures: `main`, `A`, `packaged_task`, `F`. Representative expected diagnostics include `PT p1{init}; // expected-error {{no matching constructor}}`, `PT p2{c_init}; // expected-error {{no matching constructor}}`, `PT p3{std::move(init)}; // expected-error-re {{no matching constructor for initialization of 'PT' (aka {{.+}})}}`.

## Control Flow
This is a negative compile test: the interesting behavior is expressed as ill-formed code and `expected-error`/`expected-note` comments rather than runtime execution. Local helper entities include `main`, `A`, `packaged_task`, `F`, which factor repeated cases or provide callable/test objects.

## Dependencies
Standard headers: `<future>`, `<cassert>`. Lit annotations constrain where it runs: `// UNSUPPORTED: no-threads`, `// UNSUPPORTED: c++03`.

## Integration Points
Integrated into the libc++ standard-library conformance suite at its standard-clause path, so the lit test runner maps it to the corresponding C++ standard wording area. Uses clang verify-style diagnostics; expected diagnostics are part of the test contract and must track compiler wording patterns used by libc++ tests.

## Risks
Lit feature annotations are part of the correctness boundary; changing them can accidentally run the test on unsupported dialects, platforms, or library modes. Future shared-state lifetime is easy to regress: moved-from validity, broken-promise propagation, double retrieval, and readiness at thread exit need distinct handling. Diagnostic tests can become brittle when overload resolution or compiler diagnostic text changes, even if the library contract remains correct.

## Test/Build Signals
Test type: negative verify compile test. Signals: 3 visible expected diagnostic comments. Relevant lit lines: `// UNSUPPORTED: no-threads`, `// UNSUPPORTED: c++03`.
