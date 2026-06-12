# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.ctype/locale.codecvt/locale.codecvt.members/utf_sanity_check.pass.cpp

## Purpose
- Exercises a comprehensive UTF conversion sanity check across libc++ codecvt specializations. It validates that valid Unicode scalar values round-trip across UTF-32, UTF-16, UTF-8, and, in C++20 and later, `char8_t` UTF-8 facets while invalid surrogate and out-of-range code points are rejected.

## Important APIs/Data Structures
- `std::codecvt<char32_t, char, std::mbstate_t>`, `std::codecvt<char16_t, char, std::mbstate_t>`, `std::codecvt_utf16<char32_t>`, and C++20 `std::codecvt<..., char8_t, std::mbstate_t>` specializations.
- `out` and `in` virtual member wrappers, `std::mbstate_t` state objects, pointer out-parameters such as `from_next` and `to_next`, and fixed-size UTF-8/UTF-16 staging buffers.

## Control Flow
- Builds a locale containing `codecvt_utf16<char32_t>`, obtains classic UTF facets, and initializes separate conversion states for each path.
- Iterates from code point zero through values just beyond the Unicode range. Surrogates and values at or above `0x110000` are expected to produce `error` for UTF output paths, with an MSVC guard for selected legacy behavior.
- For valid scalar values, converts UTF-32 to UTF-16 bytes, UTF-16 to UTF-8, UTF-8 back to UTF-32, UTF-32 directly to UTF-8, UTF-8 back to UTF-16, and UTF-16 bytes back to UTF-32. Each step verifies consumed and produced element counts by code point range.
- When compiling past C++17, repeats the UTF-8 path through `char8_t` extern types.

## Dependencies
- Header dependencies visible in the file: `<locale>`, `<codecvt>`, `<cassert>`, `<stdio.h>`, `"test_macros.h"`.
- Uses `test_macros.h` feature macros and lit substitutions such as wide-character availability and C++ standard level checks.

## Integration Points
- Sits in the codecvt member test directory as a broad cross-specialization invariant check complementing narrower per-member files.
- Protects integration between deprecated/removed codecvt specializations, `codecvt_utf16`, `char8_t` availability, and libc++ locale facet lookup.

## Risks
- The loop is intentionally large and can be expensive compared with single-case conformance tests.
- The test depends on exact Unicode scalar handling and has conditional behavior for availability of `char8_t` and one MSVC-specific exclusion.
- Pointer-distance assertions make any change to partial conversion semantics or buffer sizing visible immediately.

## Test/Build Signals
- Lit annotations: `XFAIL: availability-char8_t_support-missing`; `ADDITIONAL_COMPILE_FLAGS: -D_LIBCPP_DISABLE_DEPRECATION_WARNINGS -D_LIBCPP_ENABLE_CXX26_REMOVED_CODECVT`.
- Compiles with `_LIBCPP_DISABLE_DEPRECATION_WARNINGS` and `_LIBCPP_ENABLE_CXX26_REMOVED_CODECVT`; it is expected to fail when `char8_t` support is unavailable.
- The executable is assertion-driven: success is normal process exit after all `assert` and `static_assert` checks pass.

