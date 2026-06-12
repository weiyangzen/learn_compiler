# Research: sources/llvm-project/libcxx/test/std/thread/futures/futures.async/thread_create_failure.pass.cpp

## Purpose
This file documents and tests the `std::async` launch API, deferred/async execution rules, races, diagnostics, and implementation failure behavior. It is part of the libc++ standards conformance surface for `sources/llvm-project/libcxx/test/std/thread/futures/futures.async` and narrows coverage to the behavior implied by `thread_create_failure.pass.cpp`.

## Important APIs/Data Structures
Important APIs and operations: `std::async`, `std::launch`, `std::future`. Local test scaffolding/data structures: `force_thread_creation_failure`, `main`. Representative checked expressions include `assert(setrlimit(TEST_RLIMIT, &lim) == 0)`, `assert(false)`, `assert(false)`.

## Control Flow
The runtime path enters `main`, constructs the library object under test, drives a small set of deterministic operations, and validates the resulting values with assertions. Local helper entities include `force_thread_creation_failure`, `main`, which factor repeated cases or provide callable/test objects. Threaded paths coordinate worker threads with futures, condition variables, atomics, barriers, or joins so the assertion happens after the required synchronization point. Exception-sensitive branches deliberately provoke the specified error and inspect the caught exception or error code.

## Dependencies
Standard headers: `<cassert>`, `<future>`, `<system_error>`. Lit annotations constrain where it runs: `// UNSUPPORTED: no-threads, no-exceptions`, `// UNSUPPORTED: asan, hwasan`, `// UNSUPPORTED: c++03`, `// UNSUPPORTED: windows`, `// XFAIL: target={{.+}}-apple-{{.*}}`, ... .

## Integration Points
Integrated into the libc++ standard-library conformance suite at its standard-clause path, so the lit test runner maps it to the corresponding C++ standard wording area. Acts as a runtime pass test whose process exit status reflects assertion success.

## Risks
Concurrency timing is the largest risk: scheduler latency, missed notifications, or overly tight timeout expectations can make an otherwise conforming implementation look flaky. Exception and error-code checks are sensitive to exact shared-state transitions and to configurations where exceptions are disabled. Lit feature annotations are part of the correctness boundary; changing them can accidentally run the test on unsupported dialects, platforms, or library modes. Future shared-state lifetime is easy to regress: moved-from validity, broken-promise propagation, double retrieval, and readiness at thread exit need distinct handling.

## Test/Build Signals
Test type: runtime pass test. Signals: 3 runtime `assert` checks. Relevant lit lines: `// UNSUPPORTED: no-threads, no-exceptions`, `// UNSUPPORTED: asan, hwasan`, `// UNSUPPORTED: c++03`, `// UNSUPPORTED: windows`, ... .
