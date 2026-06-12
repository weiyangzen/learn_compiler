# Research: sources/llvm-project/libcxx/include/__format/format_string.h

## Purpose
This header implements low-level numeric parsing for format strings, especially argument ids, widths, and precisions. It centralizes range-checked parsing of decimal values used by the higher-level format parser.

## Important APIs/Data Structures
- `__format::__parse_number_result<Iterator>` stores the end iterator and parsed `uint32_t` value.
- `__number_max` is `INT32_MAX`, the maximum supported parsed value.
- `__parse_number` parses decimal numbers and throws on overflow.
- `__parse_arg_id` multiplexes automatic, explicit zero, and manual argument id parsing.
- Detail helpers `__parse_zero`, `__parse_automatic`, and `__parse_manual` update `basic_format_parse_context` indexing state.

## Control Flow
`__parse_arg_id` examines the first character. `0` is treated as manual id zero, `:` and `}` mean automatic indexing without consuming input, and other digits trigger manual number parsing. `__parse_number` parses up to nine digits cheaply, then performs a 10th-digit overflow check and rejects more digits. Manual and zero paths call `check_arg_id`; automatic paths call `next_arg_id`.

## Dependencies
The header depends on `format_error`, iterator concepts and traits, libc++ assertions/config, `size_t`, `uint32_t`, and `INT32_MAX`.

## Integration Points
`format_functions.h` uses `__parse_arg_id` for replacement fields. Parser helpers in `parser_std_format_spec.h` use `__parse_number`-style behavior for width and precision values.

## Risks
The parser assumes a non-empty input range when called. Overflow handling and argument-indexing side effects must remain consistent between runtime and compile-time validation. Numeric maximum changes would affect width/precision compatibility and require algorithm review.

## Test/Build Signals
Tests should cover automatic `{}`, manual `{0}`, mixed indexing errors, invalid starting characters, maximum numeric value, overflow with 10+ digits, width/precision numeric parsing through formatter specs, and constexpr diagnostics.
