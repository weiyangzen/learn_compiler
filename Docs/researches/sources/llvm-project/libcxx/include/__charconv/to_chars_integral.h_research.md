# Research: sources/llvm-project/libcxx/include/__charconv/to_chars_integral.h

## Purpose

Implements C++17 integral `to_chars` formatting for bases 2 through 36, excluding `bool`.

## Important APIs and Data Structures

Deletes the `bool` overload; defines `__to_chars_itoa`, sign-aware `__to_chars_integral`, specialized `__itoa::__integral<2/8/16>`, width helpers, generic base conversion, `__hex_to_upper`, and public integral `to_chars` overloads.

## Control Flow

Signed values write a leading minus when space permits and convert the complemented unsigned magnitude. Base 10 uses optimized decimal traits; bases 2/8/16 use lookup-table chunking; other bases compute width then fill the buffer backward by repeated division.

## Dependencies

Depends on count-leading-zero helpers, charconv tables, base-10 emitters, traits, result types, type traits, `errc`, `copy_n`, `unreachable`, numeric limits, and `ptrdiff_t`.

## Integration Points

Included by `<charconv>` for public integer formatting. It shares tables and traits with integer parsing to keep conversion logic consistent.

## Risks

Buffer-size handling must return `{last, value_too_large}` without partial success. Sign handling for minimum signed values, base validation assertions, and uppercase helper behavior are high-risk edges.

## Test/Build Signals

Tests should cover bases 2-36, signed min/max, unsigned max, zero, too-small buffers, deleted `bool`, lowercase default digits, uppercase helper users, 128-bit support, and C++23 constexpr conversion.
