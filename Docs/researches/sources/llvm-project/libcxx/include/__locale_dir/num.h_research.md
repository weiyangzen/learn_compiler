# Research: sources/llvm-project/libcxx/include/__locale_dir/num.h

## Purpose

`num.h` implements libc++'s numeric extraction and insertion facets, including localized integer, floating-point, boolean, and pointer parsing/formatting.

## Important APIs and Data Structures

- `__num_get_base` stores parse atom metadata, buffer sizes, and `__get_base`.
- `__num_get<_CharT>` prepares widened atoms, parses float tokens, and provides deprecated ABI-compatible integer stage helpers.
- `num_get<_CharT, _InputIterator>` exposes overloads for bool, signed/unsigned integers, floating types, and `void*`.
- `__num_put_base` formats narrow `printf` patterns and finds padding positions.
- `__num_put<_CharT>` widens and groups integer or floating output.
- `num_put<_CharT, _OutputIterator>` exposes formatted output overloads and delegates padding to `__pad_and_output`.

## Control Flow

Integral extraction computes the base from stream flags, handles optional sign and base prefixes, scans localized digits and thousands separators, accumulates the value with overflow detection, clamps on overflow, checks grouping, and sets EOF/fail bits.

Floating extraction widens accepted atoms, collects a normalized narrow token while tracking decimal point, exponent, hex marker, and grouping, then calls C-locale `strtof/strtod/strtold` and validates full consumption.

Insertion first formats into a narrow C-locale buffer. Integers use `to_chars` plus manual sign/base prefixes. Floating output uses C-locale `snprintf`/`asprintf`. The result is widened, localized decimal/grouping separators are inserted, padding is identified, and the final range is written.

## Dependencies

The header depends on algorithms, SIMD utility support for atom lookup, charconv, locale helpers, C-locale conversion/formatting, grouping validation, `unique_ptr`, `errno`, streambuf iterators, and iostream state.

## Integration Points

It implements `std::num_get` and `std::num_put` facets used by formatted iostream extraction/insertion for arithmetic and pointer types. It relies on `numpunct` and `ctype` facets from the active stream locale.

## Risks

Parsing combines locale rules, base prefixes, overflow behavior, grouping validation, and stream state side effects. The fast integral path uses builtins for overflow and optional SIMD atom lookup. Formatting must size buffers correctly and preserve stream flags when temporarily formatting pointers as hex.

## Test and Build Signals

Signals include localized integer/floating extraction, boolalpha parsing, pointer parse/format tests, overflow and clamp tests, grouping failbit tests, hex/octal/basefield coverage, wide-character facets, and builds with and without SIMD vector utilities.
