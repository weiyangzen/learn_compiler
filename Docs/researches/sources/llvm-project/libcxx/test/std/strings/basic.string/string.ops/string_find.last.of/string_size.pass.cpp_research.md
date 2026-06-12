# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_find.last.of/string_size.pass.cpp

## Purpose
This test verifies `std::basic_string::find_last_of(const basic_string& str, size_type pos = npos) const`, including C++20 `constexpr` support. It searches backward for the last character that belongs to another string.

## Important APIs/Data Structures
The central API is `basic_string::find_last_of(const basic_string&, size_type)`. Both operands use the same `S` string type, with `S::npos` for no result and `min_allocator` providing allocator coverage.

## Control Flow
The explicit-position helper and default-position helper assert `noexcept`, compare exact results, and validate bounds. `test0` enumerates explicit positions across many haystack/search-set combinations; `test1` checks default-position behavior. The top-level test includes an LWG 2946 braced-initializer case.

## Dependencies
The file includes `<string>` and `<cassert>`, with `test_macros.h` and `min_allocator.h`. It uses `TEST_CONSTEXPR_CXX20`, `TEST_STD_VER`, and `LIBCPP_ASSERT_NOEXCEPT`.

## Integration Points
This is the owning-string overload coverage for backward membership search. It integrates with the rest of the `string_find.last.of` suite and guards overload-resolution behavior from LWG 2946.

## Risks
Potential bugs include returning a later index than allowed by `pos`, mishandling empty search sets, or selecting the wrong overload for braced input. Reverse scans also need care to avoid unsigned underflow.

## Test/Build Signals
Passing means runtime assertions succeed for normal and `min_allocator` strings and C++20 builds can evaluate the suite at compile time. Failures point to reverse membership semantics, `noexcept`, allocator handling, or constexpr support.
