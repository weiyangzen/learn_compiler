# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_rfind/string_size.pass.cpp

## Purpose
This test verifies `std::basic_string::rfind(const basic_string& str, size_type pos = npos) const`, including C++20 `constexpr` behavior. It searches backward for an owning-string substring.

## Important APIs/Data Structures
The primary API is `basic_string::rfind(const basic_string&, size_type)`. Both haystack and needle use `S`, and result validation uses `str.size()`, `S::size_type`, and `S::npos`.

## Control Flow
The explicit-position helper asserts `noexcept`, checks the exact result, and validates that successful matches fit inside the haystack. The default-position helper checks `rfind(str)`. `test_string` enumerates empty, short, medium, and long haystacks and needles, including repeated substrings and oversized positions. The top-level test includes an LWG 2946 braced-initializer case.

## Dependencies
The file includes `<string>` and `<cassert>`, plus `test_macros.h` and `min_allocator.h`. It uses `TEST_CONSTEXPR_CXX20`, `TEST_STD_VER`, and `LIBCPP_ASSERT_NOEXCEPT`.

## Integration Points
This file is the owning-string overload coverage in the `string_rfind` suite. It complements pointer and pointer-length reverse substring tests and protects overload-resolution behavior associated with LWG 2946.

## Risks
Reverse substring search is sensitive to empty needles, position clamping, repeated matches, and choosing the last valid occurrence rather than the first. Braced initializer overload resolution is an additional compatibility risk.

## Test/Build Signals
Passing means runtime assertions succeed for normal and `min_allocator` strings, the overload remains `noexcept`, and C++20 static evaluation succeeds. Failures point to reverse substring semantics, allocator behavior, overload resolution, or constexpr support.
