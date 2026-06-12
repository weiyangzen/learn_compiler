# Research: sources/llvm-project/libcxx/test/std/thread/thread.semaphore/ctor.verify.cpp

## Purpose
This negative verifier test exercises C++20 semaphore behavior, with the local scenario centered on `ctor`. It checks the visible standard-library API and, for runtime tests, the state transitions asserted by this file.
The in-file synopsis or notes highlight: `<semaphore>`.

## Important APIs/Data Structures
Important standard-library surfaces observed in the file: `std::counting_semaphore<-1> s>`, `std::counting_semaphore`.

## Control Flow
Semaphore calls consume, release, or attempt permits, including timed and nonblocking cases where present. The expected outcome is a compile-time failure or verifier diagnostic at annotated expressions.

## Dependencies
Standard headers: `<semaphore>`. Local harness helpers: none included directly.

## Integration Points
Integrated through the libc++ `test/std` conformance suite at this exact path, where file naming selects pass, compile-pass, compile-fail, verify, or hang behavior for the lit runner. Lit directives gate the test to supported language modes and platform capabilities.

## Risks
Concurrency-sensitive checks can be affected by scheduler behavior, platform thread support, and wakeup timing Negative tests are coupled to constraints and expected diagnostics, so signature changes can alter failure shape

## Test/Build Signals
Test mode: negative verifier test. Lit directives: `UNSUPPORTED: no-threads`; `UNSUPPORTED: c++03, c++11, c++14, c++17`. Primary signal is successful compile/link/run under the libc++ test harness.
