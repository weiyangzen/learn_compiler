# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.nonmembers/string.cmp/comparison.pass.cpp

## Purpose
This C++20-and-later libc++ test validates nonmember three-way comparison for `std::basic_string`. It checks `operator<=>` between two strings and between a string and a C string, including behavior with custom character traits that yield weak ordering.

## Important APIs/Data Structures
The tested APIs are `operator<=>(const basic_string&, const basic_string&)` and `operator<=>(const basic_string&, const CharT*)`. The file uses `std::strong_ordering` for ordinary traits, `std::weak_ordering` for `constexpr_char_traits`, and helper assertions from `test_comparisons.h`: `AssertOrderAreNoexcept`, `AssertOrderReturn`, and `testOrder`. `MAKE_STRING` builds literals for multiple character types.

## Control Flow
The `test` template first verifies noexcept and return-ordering type properties. It then builds sorted arrays of normal values and values containing embedded NUL characters. Nested loops compare every pair and assert equivalent, less, or greater based on array order. C-string comparison is tested only for ordinary strings without embedded NULs because C strings terminate at NUL. `test_all_types` repeats the matrix for `std::string`, custom-traits strings, optional wide strings, `u8string`, `u16string`, and `u32string`; `main` runs and `static_assert`s it.

## Dependencies
The file includes `<string>`, `<array>`, `<cassert>`, and `<string_view>`, plus libc++ helpers `constexpr_char_traits.h`, `make_string.h`, `test_comparisons.h`, and `test_macros.h`. Lit metadata marks it unsupported before C++20.

## Integration Points
This report covers the spaceship-operator layer added to the string comparison suite. It complements the legacy `==`, `!=`, `<`, `<=`, `>`, and `>=` operator files by checking the C++20 comparison category and noexcept/return-type contracts directly.

## Risks
The major risks are returning the wrong comparison category for custom traits, mishandling embedded NULs in string/string comparison, or incorrectly applying C-string semantics to embedded-NUL cases. Because the file is C++20-only, older dialect relational operators are covered elsewhere.

## Test/Build Signals
The test should compile only in C++20 or later due to `UNSUPPORTED` metadata. Passing requires runtime assertions and `static_assert(test_all_types())` to succeed. A compile-time failure in return-type/noexcept helpers signals an API signature regression, while assertion failure signals ordering behavior regression.
