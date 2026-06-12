# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.void/assert.deref.pass.cpp

## Purpose
This runtime hardening test verifies the precondition assertion for dereferencing `std::expected<void, E>`. It confirms `operator*` fails when the object contains an error instead of a value.

## Important APIs/data structures
The file uses `std::expected<void, int>`, `std::unexpect`, `operator*`, and `TEST_LIBCPP_ASSERT_FAILURE` from `check_assertion.h`.

## Control flow
`main` constructs an error-state `std::expected<void, int>` and evaluates `*e` inside the assertion-failure harness. The expected message is `expected::operator* requires the expected to contain a value`.

## Dependencies
It includes `<expected>`, `<utility>`, and `check_assertion.h`. The test requires Unix headers, C++23, and a libc++ hardening mode other than `none`; one debug availability configuration is marked XFAIL.

## Integration points
The test targets libc++ hardened precondition checking for the void specialization's dereference observer. It validates runtime assertion wiring rather than standard exception behavior.

## Risks
Assertion message text is part of the test oracle. Changes in hardening mode behavior, verbose abort availability, or precondition wording can affect results without changing the public API.

## Test/build signals
Passing signal is a runtime test where the assertion harness observes the expected failure. If dereference succeeds or fails with a different message, the hardening signal has regressed.
