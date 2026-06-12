# Research: sources/llvm-project/libcxx/include/__format/formatter_char.h

## Purpose
This header implements formatter specializations for `char` and `wchar_t`. It supports character output, integer-style presentations of character code values, and C++23 debug escaped character formatting.

## Important APIs/Data Structures
- `__formatter_char<CharT>` owns a standard spec parser configured for integral fields.
- `parse` validates character presentation rules with `__process_parsed_char`.
- `format(CharT, Context&)` chooses character, debug, or integer formatting paths.
- `format(char, Context&)` handles formatting narrow chars through a wide-character formatter.
- Specializations are provided for `formatter<char, char>`, `formatter<char, wchar_t>`, and `formatter<wchar_t, wchar_t>` when wide characters are enabled.
- C++23 nonlocking optimization flags are set for character types.

## Control Flow
Parsing consumes and validates the format spec. Formatting with default or `c` presentation writes the character through `__format_char`; C++23 debug presentation calls escaped character formatting; other integral presentations cast the character to an unsigned code value and use `__format_integer`. Narrow-to-wide formatting casts via `unsigned char` to preserve byte values.

## Dependencies
The header depends on format concepts, parse context, primary formatter, integral formatting helpers, output helpers, parser specs, escaped-output helpers, and type traits for unsigned conversion.

## Integration Points
`format_arg_store` classifies character arguments into the character alternative, and `format_functions.h` includes this specialization for standard formatting. Escaped debug output integrates with Unicode escape tables and write-escaped helpers.

## Risks
Character range and signedness conversions are sensitive, especially for narrow char values formatted through wide contexts. Debug formatting is C++23-only. Integer presentations reuse numeric formatting, so parser validation must prevent invalid character-only combinations.

## Test/Build Signals
Tests should cover default and `c` output, numeric bases for chars, signed char edge values routed through integer formatters, `char` formatted in `wformat`, debug escaped characters, wide-character builds, and disabled unsupported char/context combinations.
