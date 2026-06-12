# Research: sources/gcc/libstdc++-v3/include/bits/parse_numbers.h

## Purpose
This header provides compile-time machinery for parsing integer literal digits and selecting a fitting integer type. It is used internally by libstdc++ facilities, notably chrono-related parsing and literal support, to reason about numeric tokens entirely in templates.

## Important APIs/Data Structures
- Namespace `__parse_int` contains the parser building blocks.
- `_Digit<_Base, _Dig>` maps a character digit to its numeric value and tags whether it is a real digit or the separator `'`.
- `_Digit_impl` centralizes base-range validation with `static_assert(_Base > _Val, "invalid digit")`.
- `_Power<_Base, _Digs...>` computes the place-value multiplier for a digit sequence while ignoring separators.
- `_Number<_Base, _Digs...>` computes the numeric value recursively and checks for `unsigned long long` overflow.
- `_Parse_int<_Digs...>` selects binary, hexadecimal, octal, or decimal interpretation from the digit prefix.
- Namespace `__select_int` defines `_Select_int<_Digs...>`, which chooses the smallest unsigned integer type whose max value can hold the parsed constant.

## Control Flow
- Parsing starts by choosing a base in `_Parse_int`: `0b`/`0B` selects base 2, `0x`/`0X` selects base 16, a leading `0` selects base 8, and otherwise base 10 is used.
- `_Power` walks the digit pack to determine the highest place value contributed by real digits, treating `'` as a separator that does not increase magnitude.
- `_Number_help` then performs recursive accumulation, multiplying each digit by the current power and descending to the next power. Separator-specialized recursion skips the character without changing the effective power.
- Invalid digits fail at compile time through `_Digit_impl` base checks, and overflow beyond `unsigned long long` fails through the division-based overflow assertion in `_Number_help`.
- Once a final `unsigned long long` value exists, `_Select_int_base` compares it against `__gnu_cxx::__int_traits` maxima for increasingly wide unsigned integer types and returns an `integral_constant` of the first fitting type.

## Dependencies
- `<type_traits>` provides `integral_constant` and conditional type selection.
- `<ext/numeric_traits.h>` provides `__gnu_cxx::__int_traits` for max-value queries when selecting a storage type.
- The implementation is gated to `__cplusplus >= 201402L`, reflecting its constexpr/template-heavy design.

## Integration Points
- The file is marked as an internal `<chrono>` header, so chrono parsing and related literal/token handling are likely the primary consumers.
- The output types are template constants, making this machinery suitable for compile-time dispatch and SFINAE-style decisions in other headers.
- Support for binary literals and digit separators extends the referenced proposal behavior to match modern literal syntax accepted by GCC/libstdc++.

## Risks
- The machinery is template-recursive and can produce opaque compile errors when fed malformed digit packs outside the intended use sites.
- Type selection only considers unsigned integral targets up to `unsigned long long`; callers needing signed interpretation or larger ranges must layer that logic elsewhere.
- Leading-zero behavior intentionally means octal parsing, which is standard for integer literals but can surprise maintainers if reused for user-facing numeric text parsing.

## Test/Build Signals
- Compile-time tests are the main signal: valid/invalid digits, separator handling, binary/octal/hex/decimal base dispatch, and overflow diagnostics should all be covered with `static_assert`.
- The file’s `__cplusplus >= 201402L` guard is a direct build constraint.
- Its placement under the chrono header set suggests integration tests should include any chrono APIs that accept or synthesize numeric literal components through templates.
