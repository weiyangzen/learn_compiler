# Research: sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_swap/swap.asan.pass.cpp

## Purpose
This libc++ test validates that `std::swap` on `std::basic_string` keeps AddressSanitizer string annotations correct across self-swaps and swaps between empty, short-string-optimized, and long-string heap representations.

## Important APIs/Data Structures
The test uses `std::basic_string<CharT>`, `std::swap`, and libc++ `is_string_asan_correct`. It creates an empty string, a short string of length 3, a long string of length 1100, and additional long strings of different sizes to force heap-buffer swaps.

## Control Flow
For each character type, `test` first self-swaps empty, short, and long strings and validates ASan annotations. It then swaps empty with short, empty with long, short with long, and long with longer buffers, checking both sides after each swap and often swapping back to cover both directions. `main` runs this for `char`, optional `wchar_t`, C++11 `char16_t`/`char32_t`, and C++20 `char8_t`.

## Dependencies
The file includes `<string>` and `<cassert>`, plus libc++ headers `test_macros.h` and `asan_testing.h`. Character-type coverage is controlled by `TEST_HAS_NO_WIDE_CHARACTERS` and `TEST_STD_VER`.

## Integration Points
This is an implementation-health test for the string swap modifier family. It complements content-based swap tests by focusing only on sanitizer annotation correctness after representation changes.

## Risks
ASan annotations can become stale when a swap exchanges inline SSO storage with heap storage or two heap buffers of different sizes. The final swap checks `long_s` and `long_s2` after swapping `long_s` with `long_s3`, which is useful for catching accidental collateral annotation changes but does not assert string contents.

## Test/Build Signals
The test passes if every `LIBCPP_ASSERT(is_string_asan_correct(...))` succeeds for the active character types. It has no constexpr branch and no expected output; sanitizer-annotation assertion failure is the key signal.
