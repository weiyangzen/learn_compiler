# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_find.last.not.of/pointer_size.pass.cpp

## Purpose
This test verifies `std::basic_string::find_last_not_of(const charT* s, size_type pos = npos) const`, including C++20 `constexpr` support. It searches backward for the last character not contained in a null-terminated rejected set.

## Important APIs/Data Structures
The primary API is `basic_string::find_last_not_of(const value_type*, size_type)`. It uses C string literals as rejected sets, `S::size_type` for positions and results, and `S::npos` for no qualifying character.

## Control Flow
Explicit and default-position helpers assert `noexcept`, validate exact results, and check that successful indexes are not after `pos`. `test0` enumerates explicit positions and set sizes; `test1` exercises the default `pos = npos` behavior. Allocator variants are run through `test_string`.

## Dependencies
The file includes `<string>` and `<cassert>`, with `test_macros.h` and `min_allocator.h`. It depends on libc++ test macros for constexpr and exception-specification checking.

## Integration Points
This file covers the C-string rejected-set overload in the `string_find.last.not.of` suite. It is adjacent to the pointer-length, string, string-view, and char overload tests for the same backward operation.

## Risks
Implementation risks include mishandling `pos = npos`, not clamping oversized positions to the last character, or miscomputing the null-terminated rejected-set length. Empty rejected sets should return the last searchable character.

## Test/Build Signals
The pass signal is clean runtime assertion execution and successful C++20 static evaluation. A failure identifies a backward negative-membership regression for the pointer overload.
