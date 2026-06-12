# Research: sources/llvm-project/libcxx/test/std/thread/futures/futures.task/futures.task.nonmembers/swap.pass.cpp

## Purpose
This file documents and tests the `std::packaged_task` member or nonmember under test, covering callable ownership, future production, reset, invocation, swap, and diagnostics. It is part of the libc++ standards conformance surface for `sources/llvm-project/libcxx/test/std/thread/futures/futures.task/futures.task.nonmembers` and narrows coverage to the behavior implied by `swap.pass.cpp`.

## Important APIs/Data Structures
Important APIs and operations: `std::future`, `std::packaged_task`, `get`, `swap`. Local test scaffolding/data structures: `main`, `packaged_task`, `R`, `A`. Representative checked expressions include `assert(!p0.valid())`, `assert(p.valid())`, `assert(f.get() == 105.0)`.

## Control Flow
The runtime path enters `main`, constructs the library object under test, drives a small set of deterministic operations, and validates the resulting values with assertions. Local helper entities include `main`, `packaged_task`, `R`, `A`, which factor repeated cases or provide callable/test objects.

## Dependencies
Standard headers: `<future>`, `<cassert>`. libc++ test support: `test_macros.h`. Lit annotations constrain where it runs: `// UNSUPPORTED: no-threads`, `// UNSUPPORTED: c++03`.

## Integration Points
Integrated into the libc++ standard-library conformance suite at its standard-clause path, so the lit test runner maps it to the corresponding C++ standard wording area. Acts as a runtime pass test whose process exit status reflects assertion success.

## Risks
Lit feature annotations are part of the correctness boundary; changing them can accidentally run the test on unsupported dialects, platforms, or library modes. Future shared-state lifetime is easy to regress: moved-from validity, broken-promise propagation, double retrieval, and readiness at thread exit need distinct handling.

## Test/Build Signals
Test type: runtime pass test. Signals: 5 runtime `assert` checks. Relevant lit lines: `// UNSUPPORTED: no-threads`, `// UNSUPPORTED: c++03`.
