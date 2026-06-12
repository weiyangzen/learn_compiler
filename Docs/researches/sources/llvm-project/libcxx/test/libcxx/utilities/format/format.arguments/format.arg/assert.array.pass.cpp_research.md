# Research: sources/llvm-project/libcxx/test/libcxx/utilities/format/format.arguments/format.arg/assert.array.pass.cpp

## Purpose
This runtime hardening test verifies that formatting a non-null-terminated character array triggers a libc++ assertion. It covers both narrow and wide character arrays when wide characters are available.

## Important APIs/data structures
The test uses `std::format`, fixed-size `char` and `wchar_t` arrays without a null terminator, and `TEST_LIBCPP_ASSERT_FAILURE` from `check_assertion.h`.

## Control flow
`main` creates a three-element non-null-terminated array and formats it with `{}` inside the assertion harness. The wide-character block repeats the same pattern under `TEST_HAS_NO_WIDE_CHARACTERS` gating.

## Dependencies
It includes `<format>` and `check_assertion.h`. The test requires C++20 or later, Unix headers, and extensive or debug libc++ hardening; one debug availability configuration is XFAIL.

## Integration points
The file tests format argument handling for character arrays and its hardened precondition detection. It protects against reading past arrays while searching for a terminator.

## Risks
The expected assertion message is part of the test. Runtime behavior depends on enabled hardening mode, and without hardening the invalid input might not be diagnosed by this path.

## Test/build signals
Passing signal is a runtime assertion failure with message `formatting a non-null-terminated array`. If formatting succeeds, hardening failed to catch an unsafe array input.
