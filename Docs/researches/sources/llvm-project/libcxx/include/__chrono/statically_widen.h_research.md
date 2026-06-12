# Research: sources/llvm-project/libcxx/include/__chrono/statically_widen.h

## Purpose

Provides compile-time selection of narrow or wide format string literals for chrono formatting.

## Important APIs and Data Structures

Defines `std::__statically_widen<_CharT>` and macro `_LIBCPP_STATICALLY_WIDEN(_CharT, str)`. With wide characters enabled it chooses between `char` and `wchar_t`; otherwise it returns the narrow string.

## Control Flow

`if constexpr` selects the matching literal for the formatter character type, avoiding runtime widening.

## Dependencies

Depends on `same_as`, config, and format character concepts.

## Integration Points

Used heavily by chrono formatter and ostream code to share format strings across `char` and `wchar_t` overloads.

## Risks

The macro depends on literal token pasting for wide strings; callers must pass string literals, not arbitrary expressions. Wide-character feature gates must match format support.

## Test/Build Signals

Tests should cover char and wchar_t chrono formatting, no-wide-character configurations, and compile-time use with expected literal types.
