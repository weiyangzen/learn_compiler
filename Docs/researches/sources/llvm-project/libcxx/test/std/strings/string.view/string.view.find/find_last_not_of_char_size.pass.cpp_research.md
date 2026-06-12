# Research: sources/llvm-project/libcxx/test/std/strings/string.view/string.view.find/find_last_not_of_char_size.pass.cpp

## Purpose
This libc++ conformance test validates `basic_string_view::find_last_not_of(charT, size_type)`: it must scan backward from `pos` for a character different from the provided character and return either the expected index or `npos` across empty, short, boundary, and longer string-view inputs.

## Important APIs/Data Structures
- Primary API under test: `basic_string_view::find_last_not_of(charT, size_type)`.
- The main data structure is `std::basic_string_view<CharT, Traits>`, with `size_type` and `npos` used to express positions and missing results.
- Test inputs use a single `value_type` character plus explicit and default position overloads.
- Helper templates named `test` normalize checks across character types and assert the noexcept contract where the file covers it.

## Control Flow
`main` runs direct assertion blocks for empty strings, missing characters, found characters at different offsets, default-position calls, and constexpr `constexpr_char_traits` cases. Each helper asserts the returned index and verifies that successful results stay within the view bounds.

## Dependencies
- Includes: `<string_view>`, `<cassert>`, `"test_macros.h"`, `"constexpr_char_traits.h"`.
- Depends on libc++ test driver, `test_macros.h`, `constexpr_char_traits.h`, standard headers `<string_view>`, `<cassert>`.
- Character coverage in this file is `char`.

## Integration Points
- Sits in libc++'s `string.view.find` suite and protects the overload-resolution and semantics of `basic_string_view::find_last_not_of(charT, size_type)`.
- Integrates with the lit test runner through `.pass.cpp` naming and `UNSUPPORTED` directives for unsupported language/library combinations.
- The constexpr checks integrate with libc++'s custom trait test coverage, catching implementations that are only correct for ordinary `std::char_traits<char>`.

## Risks
Boundary errors are the central risk: incorrect clamping of `pos`, mishandling empty needles/search sets, or returning an index outside the source view can satisfy some ordinary cases while failing standard edge cases. Reverse scans are also sensitive to off-by-one handling around `npos`, the last element, and positions greater than `size()`. The `not_of` variants invert membership, so regressions can appear when every character is in the reject set or when the reject set is empty.

## Test/Build Signals
lit directives: UNSUPPORTED: !stdlib=libc++ && (c++03 || c++11 || c++14); runtime libc++ `.pass.cpp` test with `main` returning zero after assertions; 5 compile-time assertions; 6 runtime assertion-style checks; uses `constexpr_char_traits` to exercise constexpr-friendly character-traits paths.
