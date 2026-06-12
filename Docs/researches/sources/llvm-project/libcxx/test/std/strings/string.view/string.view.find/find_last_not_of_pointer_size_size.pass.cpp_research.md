# Research: sources/llvm-project/libcxx/test/std/strings/string.view/string.view.find/find_last_not_of_pointer_size_size.pass.cpp

## Purpose
This libc++ conformance test validates `basic_string_view::find_last_not_of(const charT*, size_type, size_type)`: it must scan backward from `pos` for a character not present in the first `n` characters of a pointer-supplied set and return either the expected index or `npos` across empty, short, boundary, and longer string-view inputs.

## Important APIs/Data Structures
- Primary API under test: `basic_string_view::find_last_not_of(const charT*, size_type, size_type)`.
- The main data structure is `std::basic_string_view<CharT, Traits>`, with `size_type` and `npos` used to express positions and missing results.
- Test inputs use `const value_type*` search strings; the sized overload limits the meaningful search set or needle to the supplied `n`.
- Helper templates named `test` normalize checks across character types and assert the noexcept contract where the file covers it.

## Control Flow
The file is table-driven: `test0` through `test3` hold dense case matrices for empty strings, `pos` values inside and beyond the view, search lengths of zero through full length, and multi-size haystacks. `main` instantiates those tables for `std::string_view` and then runs constexpr checks with `basic_string_view<char, constexpr_char_traits<char>>` when the language mode supports them.

## Dependencies
- Includes: `<string_view>`, `<cassert>`, `"test_macros.h"`, `"constexpr_char_traits.h"`.
- Depends on libc++ test driver, `test_macros.h`, `constexpr_char_traits.h`, standard headers `<string_view>`, `<cassert>`.
- Character coverage in this file is `char`.

## Integration Points
- Sits in libc++'s `string.view.find` suite and protects the overload-resolution and semantics of `basic_string_view::find_last_not_of(const charT*, size_type, size_type)`.
- Integrates with the lit test runner through `.pass.cpp` naming and `UNSUPPORTED` directives for unsupported language/library combinations.
- The constexpr checks integrate with libc++'s custom trait test coverage, catching implementations that are only correct for ordinary `std::char_traits<char>`.

## Risks
Boundary errors are the central risk: incorrect clamping of `pos`, mishandling empty needles/search sets, or returning an index outside the source view can satisfy some ordinary cases while failing standard edge cases. Reverse scans are also sensitive to off-by-one handling around `npos`, the last element, and positions greater than `size()`. The `not_of` variants invert membership, so regressions can appear when every character is in the reject set or when the reject set is empty. The sized pointer overload must honor `n` exactly and must not treat the pointer argument as a longer C string.

## Test/Build Signals
lit directives: UNSUPPORTED: !stdlib=libc++ && (c++03 || c++11 || c++14); runtime libc++ `.pass.cpp` test with `main` returning zero after assertions; 5 compile-time assertions; 3 runtime assertion-style checks; uses `constexpr_char_traits` to exercise constexpr-friendly character-traits paths.
