# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_find.last.not.of/string_view_size.pass.cpp

## Purpose
This test verifies `std::basic_string::find_last_not_of(basic_string_view sv, size_type pos = npos) const`, including C++20 `constexpr` execution. It searches backward for the last character not in a non-owning view.

## Important APIs/Data Structures
The primary API is `basic_string::find_last_not_of(basic_string_view, size_type)`. `S` is a `basic_string` instantiated with `std::allocator` or `min_allocator`, and `SV` is the corresponding `basic_string_view`.

## Control Flow
The explicit-position helper and default-position helper assert `noexcept`, compare exact results, and ensure successful indexes do not exceed `pos` or `s.size() - 1`. `test0` covers explicit positions and `test1` covers the default `npos` position. `main` runs runtime and C++20 static tests.

## Dependencies
The file includes `<string>` and `<cassert>`, plus `test_macros.h` and `min_allocator.h`. It depends on `std::basic_string_view` and libc++ macros for constexpr and exception-specification checks.

## Integration Points
This is the string-view overload coverage for `find_last_not_of`. It ensures non-owning rejected sets integrate with the same behavior matrix as pointer and owning-string overloads.

## Risks
String-view specific risks include treating the view as null-terminated or selecting the wrong overload. Backward search adds risks around `pos = npos`, oversized positions, and empty haystacks.

## Test/Build Signals
Passing requires exact runtime results and successful C++20 `static_assert(test())`. Failures suggest broken view handling, backward membership logic, allocator instantiation, `noexcept`, or constexpr behavior.
