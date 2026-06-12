# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_find.first.not.of/char_size.pass.cpp

## Purpose
This test verifies `std::basic_string::find_first_not_of(charT c, size_type pos = 0) const`, including C++20 `constexpr` behavior. It checks the first character at or after `pos` that differs from a single searched character.

## Important APIs/Data Structures
The focal API is `basic_string::find_first_not_of(value_type, size_type)`. The test uses `S::value_type`, `S::size_type`, and `S::npos`, and it runs through `std::string` plus the `min_allocator` specialization.

## Control Flow
One `test` overload supplies an explicit `pos`; another exercises the default-position overload. Each verifies `LIBCPP_ASSERT_NOEXCEPT`, compares the return value to the expected index, and checks that non-`npos` results fall inside the string and not before `pos`. `test_string` covers empty strings, positions before and beyond the end, all-match strings, and mixed strings.

## Dependencies
The file includes `<string>` and `<cassert>`, with `test_macros.h` and `min_allocator.h` for libc++ test infrastructure. It depends on `TEST_CONSTEXPR_CXX20`, `TEST_STD_VER`, and `LIBCPP_ASSERT_NOEXCEPT`.

## Integration Points
This file covers the single-character negative-membership overload in the `string_find.first.not.of` suite. It complements pointer, pointer-length, string, and string-view overload tests for the same operation.

## Risks
The operation is prone to boundary mistakes when `pos == size()`, `pos > size()`, or the entire string equals the rejected character. The assertions catch misplaced indexes but do not inspect implementation complexity.

## Test/Build Signals
Passing means the overload returns the documented index or `S::npos`, remains `noexcept`, and works in C++20 constant evaluation. The libc++ lit harness normally compiles and runs this standalone pass test.
