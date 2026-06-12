# Research: sources/llvm-project/libcxx/test/std/thread/futures/futures.unique_future/copy_ctor.verify.cpp

## Purpose
This file documents and tests the `std::future` unique future operation under test, including move-only ownership, result retrieval, waiting, and sharing. It is part of the libc++ standards conformance surface for `sources/llvm-project/libcxx/test/std/thread/futures/futures.unique_future` and narrows coverage to the behavior implied by `copy_ctor.verify.cpp`.

## Important APIs/Data Structures
Important APIs and operations: `std::future`. Local test scaffolding/data structures: `f`, `future`. Representative expected diagnostics include `std::future<int> f = f0; // expected-error {{call to deleted constructor of 'std::future<int>'}}`, `std::future<int &> f = f0; // expected-error {{call to deleted constructor of 'std::future<int &>'}}`, `std::future<void> f = f0; // expected-error {{call to deleted constructor of 'std::future<void>'}}`.

## Control Flow
This is a negative compile test: the interesting behavior is expressed as ill-formed code and `expected-error`/`expected-note` comments rather than runtime execution. Local helper entities include `f`, `future`, which factor repeated cases or provide callable/test objects.

## Dependencies
Standard headers: `<future>`. Lit annotations constrain where it runs: `// UNSUPPORTED: no-threads`.

## Integration Points
Integrated into the libc++ standard-library conformance suite at its standard-clause path, so the lit test runner maps it to the corresponding C++ standard wording area. Uses clang verify-style diagnostics; expected diagnostics are part of the test contract and must track compiler wording patterns used by libc++ tests.

## Risks
Lit feature annotations are part of the correctness boundary; changing them can accidentally run the test on unsupported dialects, platforms, or library modes. Future shared-state lifetime is easy to regress: moved-from validity, broken-promise propagation, double retrieval, and readiness at thread exit need distinct handling. Diagnostic tests can become brittle when overload resolution or compiler diagnostic text changes, even if the library contract remains correct.

## Test/Build Signals
Test type: negative verify compile test. Signals: 3 visible expected diagnostic comments. Relevant lit lines: `// UNSUPPORTED: no-threads`.
