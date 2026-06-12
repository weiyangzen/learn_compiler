# Research: sources/llvm-project/libcxx/test/std/thread/futures/futures.async/async.verify.cpp

## Purpose
This file documents and tests the `std::async` launch API, deferred/async execution rules, races, diagnostics, and implementation failure behavior. It is part of the libc++ standards conformance surface for `sources/llvm-project/libcxx/test/std/thread/futures/futures.async` and narrows coverage to the behavior implied by `async.verify.cpp`.

## Important APIs/Data Structures
Important APIs and operations: `std::async`, `std::launch`. Local test scaffolding/data structures: `foo`, `f`, `operator`, `F`, `Arg`. Representative expected diagnostics include `std::async( foo, 3); // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`, `std::async(std::launch::async, foo, 3); // expected-warning {{ignoring return value of function declared with 'nodiscard' attribute}}`, `// expected-error@*:* {{static assertion failed}}`.

## Control Flow
This is a negative compile test: the interesting behavior is expressed as ill-formed code and `expected-error`/`expected-note` comments rather than runtime execution. Local helper entities include `foo`, `f`, `operator`, `F`, `Arg`, which factor repeated cases or provide callable/test objects. Threaded paths coordinate worker threads with futures, condition variables, atomics, barriers, or joins so the assertion happens after the required synchronization point.

## Dependencies
Standard headers: `<future>`. Lit annotations constrain where it runs: `// UNSUPPORTED: no-threads`, `// UNSUPPORTED: c++03, c++11, c++14, c++17`, `// expected-error@*:* {{static assertion failed}}`, `// expected-error@*:* {{no matching constructor for initialization}}`, `// expected-error@*:* 0-1 {{call to deleted constructor}}`, ... .

## Integration Points
Integrated into the libc++ standard-library conformance suite at its standard-clause path, so the lit test runner maps it to the corresponding C++ standard wording area. Uses clang verify-style diagnostics; expected diagnostics are part of the test contract and must track compiler wording patterns used by libc++ tests.

## Risks
Concurrency timing is the largest risk: scheduler latency, missed notifications, or overly tight timeout expectations can make an otherwise conforming implementation look flaky. Lit feature annotations are part of the correctness boundary; changing them can accidentally run the test on unsupported dialects, platforms, or library modes. Future shared-state lifetime is easy to regress: moved-from validity, broken-promise propagation, double retrieval, and readiness at thread exit need distinct handling. Diagnostic tests can become brittle when overload resolution or compiler diagnostic text changes, even if the library contract remains correct.

## Test/Build Signals
Test type: negative verify compile test. Signals: 6 visible expected diagnostic comments. Relevant lit lines: `// UNSUPPORTED: no-threads`, `// UNSUPPORTED: c++03, c++11, c++14, c++17`, `// expected-error@*:* {{static assertion failed}}`, `// expected-error@*:* {{no matching constructor for initialization}}`, ... .
