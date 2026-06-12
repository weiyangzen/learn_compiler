# Research: sources/llvm-project/libcxx/include/__format/write_escaped.h

## Purpose
This header implements escaped character and string output for format debug presentation, including quoting, standard escape sequences, Unicode scalar escapes, ill-formed code-unit escapes, and final width/precision handling.

## Important APIs/Data Structures
Key internal APIs are `__formatter::__write_string`, `__format_escaped_char`, `__format_escaped_string`, and `__escape`. Helpers include `__write_escaped_code_unit`, `__write_well_formed_escaped_code_unit`, `__write_escape_ill_formed_code_unit`, `__is_escaped_sequence_written`, `__to_char32`, `__escape_quotation_mark`, and the sentinel `__nul_terminator`.

## Control Flow
`__format_escaped_char` and `__format_escaped_string` build a temporary string with surrounding quotes, call `__escape`, then write through generic formatter output helpers. `__escape` iterates code points with `__unicode::__code_point_view`; well-formed code points are mapped to short escapes, quote escapes, backslash escapes, Unicode `\u{...}` escapes, or copied through. Ill-formed sequences are emitted per code unit as `\x{...}`. Precision-aware writing calls the column-width truncation path before alignment.

## Dependencies
It depends on charconv, escaped output and grapheme property tables, Unicode decoding, parser specs, formatter output, ranges algorithms, static widening, and `string_view`.

## Integration Points
String and character formatter debug modes call these helpers. The file integrates with `parser_std_format_spec.h` through parsed width/precision specs and with `unicode.h` for decoding and malformed sequence handling.

## Risks
Escaping depends on Unicode properties and on tracking whether the previous output was escaped for Grapheme_Extend rules. Temporary string construction can be expensive for large strings. Any mismatch between escaped display width and final write/truncate behavior can produce surprising alignment.

## Test/Build Signals
Relevant tests include debug formatting for chars and strings, quotes, tabs/newlines/carriage returns, backslashes, controls, spaces, combining marks, malformed UTF, `_LIBCPP_HAS_UNICODE` disabled behavior, and width/precision with escaped strings.
