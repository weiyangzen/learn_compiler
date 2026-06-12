# Research: sources/llvm-project/libcxx/test/std/thread/thread.stoptoken/stopsource/nodiscard.verify.cpp

## Purpose
This negative verifier test exercises std::stop_source state ownership and stop requests, with the local scenario centered on `nodiscard`. It checks the visible standard-library API and, for runtime tests, the state transitions asserted by this file.
The in-file synopsis or notes highlight: `[[nodiscard]] stop_token get_token() const noexcept`; `[[nodiscard]] bool stop_possible() const noexcept`; `[[nodiscard]] bool stop_requested() const noexcept`; `[[nodiscard]] friend bool operator==(const stop_source& lhs, const stop_source& rhs) noexcept`.

## Important APIs/Data Structures
Important standard-library surfaces observed in the file: `std::stop_source`, `std::stop_token`.
Additional local structures and techniques: checks exception specifications.

## Control Flow
The expected outcome is a compile-time failure or verifier diagnostic at annotated expressions.

## Dependencies
Standard headers: `<stop_token>`. Local harness helpers: none included directly.

## Integration Points
Integrated through the libc++ `test/std` conformance suite at this exact path, where file naming selects pass, compile-pass, compile-fail, verify, or hang behavior for the lit runner. Lit directives gate the test to supported language modes and platform capabilities.

## Risks
Concurrency-sensitive checks can be affected by scheduler behavior, platform thread support, and wakeup timing Negative tests are coupled to constraints and expected diagnostics, so signature changes can alter failure shape

## Test/Build Signals
Test mode: negative verifier test. Lit directives: `UNSUPPORTED: no-threads`; `UNSUPPORTED: c++03, c++11, c++14, c++17`. Primary check signals include expected diagnostic: `ignoring return value of function`.
