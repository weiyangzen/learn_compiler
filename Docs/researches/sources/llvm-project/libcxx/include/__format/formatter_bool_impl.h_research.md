# Research: sources/llvm-project/libcxx/include/__format/formatter_bool_impl.h

## Purpose
This header contains the implementation of bool formatting separated from `formatter_bool.h` to control include weight. It chooses between textual bool formatting and integer-style formatting based on the parsed presentation type.

## Important APIs/Data Structures
- `__formatter_bool_format(bool, __parser<CharT>, FormatContext&)` is the implementation function called by `formatter<bool, CharT>::format`.
- It uses `__formatter::__format_bool` for default/string output and `__formatter::__format_integer` for numeric presentations.
- It relies on `__format_spec::__type` values validated during parsing.

## Control Flow
The function switches on the parsed type. Default and string presentations route to `__format_bool`, which writes `true`/`false` or locale names. Binary, octal, decimal, and hexadecimal presentations cast the bool to `unsigned` and format it through the integer path. Any other type is treated as an internal parser-validation failure and is unreachable.

## Dependencies
The header depends on `formatter_bool.h`, `formatter_integral.h`, the parser spec, libc++ assertions, and unreachable support.

## Integration Points
`format_functions.h` includes this header so top-level formatting APIs have the bool implementation. The integer formatting helpers supply numeric formatting and locale-aware grouping when requested.

## Risks
The function assumes `formatter_bool::parse` already filtered invalid types. If validation and switch cases diverge, invalid formats can reach unreachable code. Numeric bool formatting intentionally promotes to `unsigned`, so changes to integer formatting affect bool numeric output.

## Test/Build Signals
Tests should exercise every accepted bool presentation, invalid presentation rejection at parse time, locale-specific true/false names, numeric padding/alignment, and builds that include only `formatter_bool.h` versus full `<format>`.
