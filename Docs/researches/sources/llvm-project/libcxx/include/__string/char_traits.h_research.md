# Research: sources/llvm-project/libcxx/include/__string/char_traits.h

## Purpose
Defines libc++ `std::char_traits` specializations for standard character types plus shared string/search helper functions.

## Important APIs/Data Structures
Specializations cover `char`, conditionally `wchar_t`, conditionally `char8_t`, `char16_t`, and `char32_t`. `__char_traits_base` centralizes common typedefs and operations. Helper functions implement string find/rfind/find_first_of/find_last_of/find_not_of and hashing.

## Control Flow
Character operations delegate to constexpr C-function wrappers where possible. `char` compare uses builtin memcmp at runtime and special constant-evaluation paths. UTF-16/UTF-32 compare and length loop manually. Substring search uses a first-character scan followed by full compare; reverse and not-of helpers scan from adjusted positions.

## Dependencies
Uses algorithms (`find`, `find_end`, `find_first_of`, `fill_n`, `min`), comparison category, `mbstate_t`, constexpr C functions, pointer-overlap checks, hashing, C headers, and optional wide-character support.

## Integration Points
Used by `basic_string`, `basic_string_view`, streams, and related string internals. The search helpers are implementation utilities for string member functions.

## Risks
Signed `char` ordering must use unsigned comparison. `copy` asserts non-overlap while `move` allows overlap. Constant-evaluation behavior differs by compiler builtins and must stay equivalent to runtime behavior. Wide/char8 support is feature-gated.

## Test/Build Signals
Tests should cover all character specializations enabled by platform macros, constexpr and runtime compare/length/find/move/copy/assign, overlap assertions for copy, EOF conversion, string search edge cases, and hash helper behavior.
