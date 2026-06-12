# Research: sources/llvm-project/libcxx/include/__format/formatter_integral.h

## Purpose
This header contains the shared implementation for formatting integral-like values: signs, bases, prefixes, grouping, character output, and bool text. It is used by integer, bool, char, and pointer formatter frontends.

## Important APIs/Data Structures
- `__insert_sign` writes `-`, `+`, or space signs.
- `__determine_grouping` expands locale grouping rules into concrete digit group sizes.
- `__format_char` range-checks and writes a character value.
- `__to_buffer` wraps integral `std::to_chars`.
- `__buffer_size<T, Base>()` computes stack buffer sizes for bases 2, 8, 10, and 16.
- `__write_using_decimal_separators` writes grouped decimal output.
- `__format_integer` overloads format unsigned and signed values with base selection, prefixes, zero padding, and uppercase transformation.
- `__bool_strings` and `__format_bool` implement textual bool formatting.

## Control Flow
Signed formatting converts negative values into their unsigned magnitude and records the sign separately. Base selection chooses a stack buffer size and prefix, then writes sign/prefix and digits with `to_chars`. Locale-specific decimal formatting may compute grouping and route to the separator writer. Zero padding writes sign/prefix before padding and adjusts width so the digits align correctly. Uppercase hexadecimal output transforms digit characters at write time. Bool formatting uses locale names when requested or static `true`/`false` strings otherwise.

## Dependencies
The header depends on integral `to_chars`, charconv traits, arithmetic concepts, format concepts/errors, output helpers, parser specs, iterator traits, pointer traits, `errc`, unsigned conversions, arrays, limits, strings, string views, and optional locale support.

## Integration Points
`formatter_integer.h`, `formatter_bool_impl.h`, `formatter_char.h`, and `formatter_pointer.h` all call these helpers. It also depends on `formatter_output.h` for padding, copying, and transformed writes.

## Risks
Integer formatting is sensitive around minimum signed values, sign and prefix placement with zero padding, alternate octal prefix rules, locale grouping edge cases, and character range checks. Buffer-size formulas must remain sufficient for 128-bit and platform-specific integer types. Locale grouping ignores zero-sized groups by design.

## Test/Build Signals
Tests should cover signed minimum values, all bases and alternate forms, uppercase transformation, zero padding with signs/prefixes, center/right/left alignment, locale grouping, bool locale names, character range errors, 128-bit values, and no-localization builds.
