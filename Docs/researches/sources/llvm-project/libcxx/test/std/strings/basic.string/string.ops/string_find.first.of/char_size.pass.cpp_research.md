# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_find.first.of/char_size.pass.cpp

## Purpose
This test verifies `std::basic_string::find_first_of(charT c, size_type pos = 0) const`, including C++20 `constexpr` support. It checks the first occurrence of a single character at or after a requested position.

## Important APIs/Data Structures
The important API is `basic_string::find_first_of(value_type, size_type)`. The test uses `S::value_type`, `S::size_type`, and `S::npos`, and instantiates with `std::string` and `min_allocator` strings.

## Control Flow
The helper with explicit `pos` asserts `noexcept`, validates the returned index, and checks that successful results lie in `[pos, size())`. The default-position helper verifies calls without `pos`. `test_string` covers empty strings, no-match strings, matches after the start position, and positions at or beyond the end.

## Dependencies
The file includes `<string>` and `<cassert>`, with `test_macros.h` and `min_allocator.h`. It relies on `LIBCPP_ASSERT_NOEXCEPT`, `TEST_CONSTEXPR_CXX20`, and standard-version gating for allocator and static-assert paths.

## Integration Points
This file is the single-character first-membership test in the `string_find.first.of` suite. It complements pointer, string, and string-view search-set overload tests for the same operation.

## Risks
Boundary risks include returning a match before `pos`, failing when the match is at the last valid index, or mishandling `pos > size()`. The single-character overload may use different implementation shortcuts, so it needs dedicated coverage.

## Test/Build Signals
Passing means exact results, `noexcept`, allocator variants, and C++20 constant evaluation all succeed under the libc++ test runner.
