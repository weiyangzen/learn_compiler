# Research: sources/llvm-project/libcxx/include/__charconv/from_chars_integral.h

## Purpose

Implements C++17 integer `from_chars` parsing for all supported integral types except `bool`.

## Important APIs and Data Structures

Deletes the `bool` overload; defines `__sign_combinator`, `__in_pattern`, `__in_pattern_result`, `__subject_seq_combinator`, `__from_chars_atoi`, base-generic `__from_chars_integral`, the `__from_chars_log2f_lut`, and public integral `from_chars` overloads with and without base.

## Control Flow

Parsing skips leading zeroes, validates at least one digit, then either uses optimized decimal chunk reading through `__itoa::__traits` or a base-generic loop guarded by overflow checks. Signed parsing delegates to unsigned parsing and then applies sign/range validation.

## Dependencies

Depends on result type, charconv traits, assertions, `errc`, integral/sign traits, unsigned conversion helpers, and numeric limits.

## Integration Points

Included by `<charconv>` for public integer parsing and shares decimal tables/overflow helpers with integer formatting.

## Risks

Overflow boundaries, negative minimum values, base range preconditions, and pointer advancement after overflow are subtle. The code intentionally does not accept prefixes such as `0x`, so tests must distinguish standard behavior from `strto*` behavior.

## Test/Build Signals

Tests should cover every base 2-36, signed min/max, unsigned max, leading zeroes, empty and invalid input, overflow pointer placement, uppercase/lowercase digits, C++23 constexpr use, and deleted `bool` overloads.
