# Research: sources/llvm-project/libcxx/include/__format/formatter_integer.h

## Purpose
This header defines standard formatter specializations for signed and unsigned integral types. It parses integer format specs and delegates canonicalized values to the shared integral formatting implementation.

## Important APIs/Data Structures
- `__formatter_integer<CharT>` stores a `__format_spec::__parser<CharT>`.
- `parse` consumes integral fields and validates them with `__process_parsed_integer`.
- `format` handles character presentation specially, then converts the input to a 32-, 64-, or 128-bit canonical type with `__make_32_64_or_128_bit_t`.
- Specializations cover signed char, short, int, long, long long, unsigned variants, and optional 128-bit types.
- C++23 nonlocking optimization flags are provided for supported integral types.

## Control Flow
The parser validates the display type. At format time, parsed specs are materialized using the context, allowing dynamic width or precision checks. If the requested type is character, the value is range-checked and written through `__format_char`; otherwise the value is cast to a reduced canonical integral type and sent to `__format_integer`.

## Dependencies
This header depends on arithmetic concepts, format concepts, parse context, primary formatter, shared integral/output helpers, parser specs, and type traits for canonical integer widths.

## Integration Points
`format_arg_store` maps standard integer arguments to the canonical erased alternatives that eventually use these specializations. `formatter_bool_impl` and `formatter_pointer` also reuse the shared integer path.

## Risks
Canonicalization must not lose range for extended or platform-specific integer widths. Character presentation must reject values outside the target character type. Optional 128-bit support changes available specializations and argument tags.

## Test/Build Signals
Tests should cover every integer specialization, all numeric bases, alternate form, sign, zero padding, alignment, character presentation range checks, dynamic width, locale-specific grouping via shared helpers, 128-bit builds, and nonlocking flags in C++23.
