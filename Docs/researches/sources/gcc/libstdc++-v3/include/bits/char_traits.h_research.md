# Research: sources/gcc/libstdc++-v3/include/bits/char_traits.h

## Purpose
This header defines the character-traits abstraction used by `std::basic_string`, iostreams, and other text-oriented standard library components. It provides generic traits behavior for arbitrary character-like types and optimized specializations for the standard character types.

## Important APIs/data structures
- `__gnu_cxx::_Char_types<_CharT>`: maps a character type to associated `int_type`, and in hosted builds also `pos_type`, `off_type`, and `state_type`.
- `__gnu_cxx::char_traits<_CharT>`: generic base implementation exposing:
  - `char_type`, `int_type`, and hosted-only stream position/state types
  - optional `comparison_category = std::strong_ordering`
  - core operations `assign`, `eq`, `lt`, `compare`, `length`, `find`, `move`, `copy`, `assign` for buffers, `to_char_type`, `to_int_type`, `eq_int_type`, `eof`, and `not_eof`
- `std::char_traits<_CharT>` generic specialization inherits from `__gnu_cxx::char_traits<_CharT>`.
- Explicit standard specializations:
  - `std::char_traits<char>`
  - `std::char_traits<wchar_t>` when `_GLIBCXX_USE_WCHAR_T`
  - `std::char_traits<char8_t>`
  - `std::char_traits<char16_t>`
  - `std::char_traits<char32_t>`
- `std::__detail::__char_traits_cmp_cat(int)`: converts an integer comparison result into the proper three-way comparison category when C++20 comparison support is enabled.

## Control flow
- The header first establishes the generic `__gnu_cxx::char_traits` algorithms:
  - `compare` walks the two sequences and returns `-1`, `0`, or `1` using `lt`,
  - `length` scans until the default-constructed character terminator,
  - `find` scans for a matching character,
  - `move`, `copy`, and buffer `assign` choose between constexpr-friendly loops and low-level builtins depending on constant-evaluation context and type traits.
- The generic `move` path is careful about overlap:
  - in constant evaluation it may copy backward manually when ranges overlap,
  - otherwise it uses `__builtin_memmove`.
- The generic `copy` path assumes non-overlap and uses `__builtin_memcpy` outside constant evaluation.
- Specializations then override operations for standard code units:
  - `char` and `char8_t` use byte-oriented builtins where possible,
  - `wchar_t` uses wide-character C library routines such as `wmemmove`,
  - `char16_t` and `char32_t` use loops or builtins with code-unit-size scaling.
- EOF/int conversions differ by specialization:
  - `char` uses `EOF`-compatible `int_type`,
  - `wchar_t` uses wide-character EOF conventions,
  - `char16_t` and `char32_t` use unsigned integer types and explicit sentinel handling.
- In C++20 comparison mode, `__char_traits_cmp_cat` inspects whether the traits type defines `comparison_category`; if so it returns that category from `__cmp <=> 0`, otherwise it falls back to `weak_ordering`.

## Dependencies
- Direct includes:
  - `<bits/c++config.h>`
  - `<bits/postypes.h>` in hosted builds
  - `<cwchar>` when wide-character support is enabled
  - `<type_traits>` and possibly `<cstdint>` in C++11+
  - `<compare>` and `<bits/stl_construct.h>` in C++20+
- Runtime/library dependencies visible in code:
  - `std::construct_at` in constexpr assignment paths
  - `__builtin_memmove`, `__builtin_memcpy`, and trivial-type checks for optimized buffer operations
  - wide-character functions/macros such as `wmemmove`, `wmemcpy`, `wmemset`, and `WEOF`

## Integration points
- `basic_string` relies on these traits for copying, comparing, assigning terminators, computing lengths, and establishing the comparison category for `<=>`.
- Hosted iostream types consume the `pos_type`, `off_type`, and `state_type` aliases.
- The generic `std::char_traits<_CharT>` inheritance model allows unusual character types to specialize `__gnu_cxx::_Char_types` or `__gnu_cxx::char_traits` without specializing `std` for fundamental types.
- `__detail::__char_traits_cmp_cat` is used by string comparison operators to translate `compare()` results into three-way comparison return types.

## Risks
- This file sits at a low level in the text stack. Errors here propagate into strings, streams, and any algorithm using traits-based character operations.
- The generic implementation assumes a zero-valued terminator and simple code-unit semantics. That is standard for the intended use cases, but custom traits authors must understand the contract carefully.
- Constant-evaluation support adds alternate code paths for `assign`, `move`, and `copy`; mismatches between constexpr loops and runtime builtin behavior would be hard to detect.
- Specializations intentionally differ in `int_type`/EOF handling, especially for UTF code-unit types. Inconsistent sentinel treatment would cause subtle parsing or stream-state bugs.
- The file is heavily configuration-sensitive: hosted vs. freestanding, wchar enabled vs. disabled, and C++20 comparison support all change available APIs and implementation branches.

## Test/build signals
- Feature/build signals include:
  - `_GLIBCXX_HOSTED` for stream-related typedef availability,
  - `_GLIBCXX_USE_WCHAR_T` for `wchar_t` specialization,
  - `__cpp_lib_three_way_comparison` / C++20 for `comparison_category` and `__char_traits_cmp_cat`.
- The implementation uses `constexpr` aggressively, which signals these operations are intended to be usable during constant evaluation in newer language modes.
- `static_assert` inside `__char_traits_cmp_cat` ensures a declared `comparison_category` participates in a valid common comparison category, providing a direct compile-time check for traits used with `<=>`.
