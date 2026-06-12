# Research: sources/llvm-project/libcxx/include/__format/formatter_bool.h

## Purpose
This header declares and defines the standard `formatter<bool, CharT>` specialization while keeping the heavier formatting implementation in a separate implementation header.

## Important APIs/Data Structures
- `formatter<bool, CharT>` owns a `__format_spec::__parser<CharT>`.
- `parse` accepts integral-format fields and then validates them for bool formatting with `__process_parsed_bool`.
- `format` delegates to `__formatter_bool_format`.
- C++23 marks `bool` as eligible for `enable_nonlocking_formatter_optimization`.

## Control Flow
During parsing, the formatter consumes the standard format spec and validates display type rules for booleans. During formatting, it passes the bool value, parser state, and format context to the implementation function declared here and defined in `formatter_bool_impl.h`.

## Dependencies
The header depends on format concepts, the primary formatter template, and the standard-format-spec parser. It avoids pulling in integer/string formatting machinery directly.

## Integration Points
`format_functions.h` includes `formatter_bool_impl.h` for full bool formatting. `format_arg_store` classifies bool arguments as the dedicated bool alternative, and `__visit_format_arg` dispatches them to this formatter.

## Risks
Splitting declaration and implementation reduces include cost but requires all callers that actually format bools to include the implementation header. Parser validation must accept both string-style bool output and numeric integer presentations.

## Test/Build Signals
Tests should cover default `true`/`false`, string presentation, binary/octal/decimal/hex presentations, alignment/width/sign rejection or acceptance as specified, locale-specific bool names through the implementation, and C++23 nonlocking optimization metadata.
