# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_find.last.not.of/char_size.pass.cpp

## Purpose
This test verifies `std::basic_string::find_last_not_of(charT c, size_type pos = npos) const`, including C++20 `constexpr` behavior. It searches backward for the last character not equal to a single rejected character.

## Important APIs/Data Structures
The focal API is `basic_string::find_last_not_of(value_type, size_type)`. The test uses `S::value_type`, `S::size_type`, `S::npos`, and allocator-parametric `basic_string` instantiations.

## Control Flow
The explicit-position helper asserts `noexcept`, checks the exact result, and verifies successful indexes are `<= pos` and within the string. The default-position helper checks the overload using `pos = npos`. `test_string` covers empty strings, all-rejected strings, mixed strings, and positions at or beyond the end.

## Dependencies
The file includes `<string>` and `<cassert>`, plus `test_macros.h` and `min_allocator.h`. It relies on `LIBCPP_ASSERT_NOEXCEPT`, `TEST_CONSTEXPR_CXX20`, and standard-version guards.

## Integration Points
This file covers the single-character overload in the backward negative-membership suite. It complements pointer, pointer-length, string, and string-view overloads for `find_last_not_of`.

## Risks
Backward search is prone to off-by-one mistakes around `pos = npos`, `pos >= size()`, and index 0. The all-rejected cases check that `S::npos` is returned instead of underflowing.

## Test/Build Signals
Passing means runtime assertions validate indexes and `noexcept`, while C++20 builds also satisfy `static_assert(test())`. The file is meant for libc++ lit execution.
