# Research: sources/llvm-project/libcxx/include/__format/formatter_tuple.h

## Purpose
This C++23 header implements formatter specializations for `std::pair` and `std::tuple`. It formats tuple-like values with configurable separators/brackets, optional map-style pair presentation, element debug formatting, and outer width handling.

## Important APIs/Data Structures
- `__formatter_tuple<CharT, Tuple, Args...>` stores underlying element formatters, separator text, opening bracket text, closing bracket text, and a tuple parser.
- `set_separator` and `set_brackets` customize delimiters.
- `parse` handles tuple-specific fields including bracket suppression and pair-style `m` presentation.
- `format` writes directly when no width is requested or buffers into `__retarget_buffer` before padding.
- `__format_tuple` writes brackets, separators, and each element formatter's output.
- Specializations cover `formatter<pair<Args...>, CharT>` and `formatter<tuple<Args...>, CharT>` when all elements are formattable.

## Control Flow
Parsing first consumes tuple-level format fields. If brackets are cleared it removes delimiters; if an `m` marker appears it requires exactly two elements, changes the separator to `": "`, and suppresses brackets. It then parses each underlying formatter with the same context and calls `__set_debug_format` when supported. Formatting without width streams directly to the outer context. Formatting with width creates a retarget buffer, formats into it through a retargeted context, then writes the buffered string with string padding.

## Dependencies
The header depends on ranges copy, statically widened literals, format buffers, concepts, context/error/parse headers, primary formatter, output helpers, parser specs, tuple/pair utilities, integer sequences, remove-cvref traits, and string views.

## Integration Points
The formatter participates in C++23 `<format>` tuple formatting and works with the retargeted context in `format_context.h`. It relies on element formatter specializations and parser support for tuple fields.

## Risks
The parser calls underlying formatter `parse` without a nested element-specific spec, so unusual user formatter parsers could have side effects. Width buffering uses an estimated initial size and retargeted argument lookups, which do not support handles. The `m` presentation is valid only for two-element pair/tuple values.

## Test/Build Signals
Tests should cover pairs, empty and multi-element tuples, custom separators/brackets through formatter APIs, `n` bracket suppression, `m` pair-style formatting, width/alignment on whole tuples, nested tuples, element debug formatting, user-defined element formatters, and invalid `m` on non-two-element tuples.
