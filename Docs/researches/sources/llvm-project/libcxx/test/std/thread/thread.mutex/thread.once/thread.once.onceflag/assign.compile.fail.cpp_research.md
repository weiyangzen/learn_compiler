# Research: sources/llvm-project/libcxx/test/std/thread/thread.mutex/thread.once/thread.once.onceflag/assign.compile.fail.cpp

## Purpose
This negative compile-fail test exercises std::once_flag construction and special members, with the local scenario centered on `assign`. It checks the visible standard-library API and, for runtime tests, the state transitions asserted by this file.
The in-file synopsis or notes highlight: `<mutex>`; `struct once_flag`; `once_flag& operator=(const once_flag&) = delete`.

## Important APIs/Data Structures
Important standard-library surfaces observed in the file: `std::once_flag`.

## Control Flow
`main` constructs the target objects and runs the local checks. The expected outcome is a compile-time failure or verifier diagnostic at annotated expressions.

## Dependencies
Standard headers: `<mutex>`. Local harness helpers: none included directly.

## Integration Points
Integrated through the libc++ `test/std` conformance suite at this exact path, where file naming selects pass, compile-pass, compile-fail, verify, or hang behavior for the lit runner. Lit directives gate the test to supported language modes and platform capabilities.

## Risks
Concurrency-sensitive checks can be affected by scheduler behavior, platform thread support, and wakeup timing Negative tests are coupled to constraints and expected diagnostics, so signature changes can alter failure shape

## Test/Build Signals
Test mode: negative compile-fail test. Lit directives: `UNSUPPORTED: no-threads`. Primary signal is successful compile/link/run under the libc++ test harness. A successful runtime path reaches `return 0`.
