# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_insert/size_string_size_size.pass.cpp

## Purpose
This libc++ conformance test validates `std::basic_string::insert(size_type pos1, const basic_string& str, size_type pos2, size_type n)` and the C++14 defaulted-`n` overload. It exercises empty, short, medium, and long strings; insertion at the front, middle, and end; clipping when `n` extends past the source string; and `std::out_of_range` behavior when either position is invalid.

## Important APIs/Data Structures
- `template <class S> test(...)` calls the five-argument insert overload, checks `__invariants()`, value equality, and AddressSanitizer string annotations through `is_string_asan_correct`.
- `template <class S> test_npos(...)` calls the four-argument overload with implicit `npos`.
- `test0` through `test30` form a generated-style matrix over source and destination sizes and position/count combinations.
- `test<S>()` runs the full matrix for each string instantiation.
- Covered string types are `std::string`, `std::basic_string<char, std::char_traits<char>, min_allocator<char>>`, and `std::basic_string<char, std::char_traits<char>, safe_allocator<char>>` when the language mode supports them.

## Control Flow
Each helper snapshots the original destination string before invoking `insert`. Valid inputs mutate `s`, then assert the expected result and libc++ internal invariants. Invalid `pos1` or `pos2` paths are compiled only when exceptions are available and not during constant evaluation; they require `std::out_of_range` and verify the destination string remains unchanged. `main()` dispatches `test<S>()` for all allocator variants, while C++20-and-newer modes also use `static_assert` on each matrix function to validate `constexpr` behavior.

## Dependencies
The test depends on `<string>`, `<stdexcept>`, and `<cassert>`, plus libc++ test support headers `test_macros.h`, `min_allocator.h`, and `asan_testing.h`. It uses libc++-specific `LIBCPP_ASSERT`, `TEST_CONSTEXPR_CXX20`, `TEST_STD_VER`, `TEST_HAS_NO_EXCEPTIONS`, `TEST_IS_CONSTANT_EVALUATED`, `min_allocator`, `safe_allocator`, and the non-standard `basic_string::__invariants()` hook.

## Integration Points
This file sits in the libc++ `std/strings/basic.string/string.modifiers/string_insert` test suite and targets the implementation of string insertion by substring. It cross-checks allocator-specific string layouts, SSO-to-heap transitions, runtime exception semantics, and C++20 constant evaluation. Its ASan checks integrate with libc++'s contiguous-container annotation testing.

## Risks
The test is intentionally large and repetitive, so coverage changes can be hard to audit manually. It assumes libc++ internal invariant and ASan helper availability, making it non-portable outside the libc++ test harness. Exception tests are skipped in constant evaluation, so compile-time coverage only proves successful cases. The matrix focuses on `char` strings and allocator variants, not custom traits or wide character types.

## Test/Build Signals
Expected signal is a passing libc++ `.pass.cpp` compile-and-run test. In C++20 or later, the many `static_assert` calls also require the tested overloads to be `constexpr`-usable. Failure modes include assertion mismatches, invalid invariant checks, ASan annotation failures, missing `out_of_range`, mutation after exceptions, or compile failures in older language modes if allocator/test macros are mishandled.
