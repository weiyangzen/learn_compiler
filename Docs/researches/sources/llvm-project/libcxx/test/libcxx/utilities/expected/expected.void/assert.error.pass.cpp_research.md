# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.void/assert.error.pass.cpp

## Purpose
This runtime hardening test verifies the precondition assertions on `std::expected<void, E>::error()`. It confirms every ref-qualified `error()` overload asserts when the expected object contains a value.

## Important APIs/data structures
The file uses `std::expected<void, int>`, `std::in_place`, `std::as_const`, `std::move`, and `TEST_LIBCPP_ASSERT_FAILURE`. It covers const lvalue, mutable lvalue, rvalue, and const rvalue access.

## Control flow
`main` constructs a value-state `std::expected<void, int>` and checks four `error()` expressions against the same expected assertion message.

## Dependencies
It includes `<expected>`, `<utility>`, and `check_assertion.h`. It requires Unix headers, C++23, and active libc++ hardening; one debug availability configuration is XFAIL.

## Integration points
The test validates hardened precondition enforcement for the void specialization's error observer. It complements the dereference assertion test by checking the opposite state precondition.

## Risks
The test is tied to assertion text and hardening infrastructure. An implementation that changes assertion dispatch or message wording must update this test.

## Test/build signals
Passing signal is a runtime run where all four invalid `error()` calls are caught by the assertion harness. Any missing assertion means one ref-qualified observer path lacks the precondition check.
