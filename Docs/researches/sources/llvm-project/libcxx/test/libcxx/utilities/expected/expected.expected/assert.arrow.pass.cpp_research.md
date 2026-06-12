# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.expected/assert.arrow.pass.cpp

## Purpose
Checks hardening assertions for `std::expected::operator->` when no value is present.

## Important APIs/Data Structures
`std::expected`, `std::unexpect`, `operator->`, `std::as_const`, and assertion helpers.

## Control Flow
`main` constructs an error-state `expected<int,int>` and invokes mutable and const `operator->`, expecting assertion failures for both.

## Dependencies
Includes `<expected>`, `<utility>`, and `check_assertion.h`; requires C++23, unix headers, and non-none hardening.

## Integration Points
Covers value-access preconditions for `expected` pointer-like access.

## Risks
Assertion message is libc++-specific. Test only runs in hardening-enabled modes.

## Test/Build Signals
Passing means invalid arrow access is caught by hardening.
