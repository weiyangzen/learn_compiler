# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/formatted_size.pass.cpp

## Purpose
This runtime test validates non-locale `std::formatted_size` overloads. It verifies that the size-only API returns the same length as the expected formatted output from the shared format corpus.

## Important APIs/Data Structures
The file targets `std::formatted_size(fmt, args...)` for `format-string` and `wformat-string`. Expected values are represented as `std::basic_string_view<CharT>`, and arguments are forwarded through a templated lambda.

## Control Flow
The `test` lambda computes a `std::size_t` and asserts it equals `expected.size()`. `main` runs the shared `format_tests` driver for `char`, char-to-`wchar_t`, and optional `wchar_t` cases.

## Dependencies
It includes `<format>`, `<cassert>`, `<vector>`, and helper headers `format_tests.h`, `string_literal.h`, and `test_format_string.h`. The helper headers provide the actual matrix of format cases.

## Integration Points
This file connects the common format-function test corpus to the size calculation API, making size computation track the output behavior expected elsewhere.

## Risks
The test only observes aggregate length, not the produced content. It intentionally does not test exceptions because many invalid literal formats are compile-time errors after P2216.

## Test/Build Signals
The test is C++20-only, disabled for a GCC always-inline issue, and expected to fail on platforms missing floating-point `to_chars`. Assertion success is the runtime signal.
