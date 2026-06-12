# Research: sources/llvm-project/libcxx/include/__format/range_formatter.h

## Purpose
This C++23 header implements `std::range_formatter`, the reusable formatter that formats a range element-by-element with configurable separators, brackets, and optional string/debug-string range modes.

## Important APIs/Data Structures
`range_formatter<_Tp, _CharT>` stores an underlying `formatter<_Tp, _CharT>`, a `__format_spec::__parser<_CharT>`, separator text, and opening/closing brackets. Public APIs include `set_separator`, `set_brackets`, `underlying`, `parse`, and `format`.

## Control Flow
`parse` first parses range-level options using `__fields_range`, handles range-specific type options (`m`, `s`, `?s`), applies `n` bracket clearing after type parsing, optionally consumes a `:` range-underlying-spec, then delegates remaining parsing to the underlying element formatter. `format` resolves dynamic specs; if width is requested it formats into a retarget buffer before applying string alignment. Without width it writes directly. Character ranges with type `s` or `?s` format as string or debug string; otherwise the formatter writes opening bracket, each element separated by the separator, then closing bracket.

## Dependencies
The header depends on format buffers, format contexts, formatter output, parser specs, concepts, pair-like detection, ranges accessors, and `string_view`.

## Integration Points
`range_default_formatter.h` uses this class for default sequence, set, and map formatting. Pair/tuple element formatters can be reached through `underlying()` so map defaults can set `": "` separators inside entries.

## Risks
Parsing has several standard constraints: `n` cannot combine with `s`/`?s`, and string range types cannot have an underlying spec. Width handling buffers the whole rendered range, so very large sized or infinite ranges remain a practical risk. Type `m` must only apply to pair-like elements.

## Test/Build Signals
C++23 range formatter tests should cover separators, bracket clearing, map `m`, string `s`, debug string `?s`, underlying specs, invalid option combinations, width alignment, and sized versus unsized input ranges.
