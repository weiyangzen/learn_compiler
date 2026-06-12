# Research: sources/llvm-project/libcxx/include/__format/parser_std_format_spec.h

## Purpose
This header implements libc++'s parser and validation machinery for the standard format-spec grammar, with shared support for chrono format specs and string column-width estimation. It is a central internal dependency for `std::formatter` specializations.

## Important APIs/Data Structures
`std::__format_spec::__parser<_CharT>` stores parsed alignment, sign, alternate form, locale flag, type, dynamic width/precision state, fill code point, and chrono flags. `__fields` selects which grammar elements a formatter accepts. `__parsed_specifications<_CharT>` is the compact output object passed to formatting routines. The header also defines `__alignment`, `__sign`, `__type`, type masks, `__parse_arg_id`, `__substitute_arg_id`, validation helpers, display-type processors, and `__estimate_column_width`.

## Control Flow
`__parser::__parse` walks format text in spec order: fill/alignment, sign, alternate form, zero padding, width, precision, locale form, range bracket clearing, and type. It conditionally parses fields according to `__fields`, with stricter compile-time diagnostics through `is_constant_evaluated`. Dynamic width and precision parse nested arg-ids, then resolve them later through `__get_width` and `__get_precision` by reading the format context. Validation reruns after type parsing because some options are allowed only for certain display types.

## Dependencies
It depends on format argument parsing, `format_error`, `format_parse_context`, `format_string`, Unicode decoding, the width estimation table, iterator concepts, type traits, `string`, and `string_view`.

## Integration Points
Numeric, string, pointer, chrono, tuple, and range formatters use the parser via field profiles such as `__fields_integral`, `__fields_string`, and `__fields_range`. `range_formatter.h` directly uses `__fields_range` and `__get_parsed_std_specifications`; `write_escaped.h` uses the parsed specs for escaped string output.

## Risks
This code is ABI-sensitive because formatter specializations may embed `__parser`. Bitfield layout is guarded by `static_assert(sizeof(...) == 16)`. Unicode fill parsing, dynamic arg substitution, and compile-time/runtime diagnostic differences are high-risk areas. Width estimation must avoid splitting extended grapheme clusters.

## Test/Build Signals
Strong signals include libc++ format parser tests, compile-time format-string diagnostics, dynamic width/precision tests, chrono format tests, range formatter tests, Unicode truncation tests, and builds with and without wide characters and Unicode support.
