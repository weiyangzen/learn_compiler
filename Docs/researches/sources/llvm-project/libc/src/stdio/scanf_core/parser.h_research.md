# Research: sources/llvm-project/libc/src/stdio/scanf_core/parser.h

## Purpose

`parser.h` parses scanf format strings into `FormatSection` records for literal matching and conversion execution.

## Important APIs/data structures

Important APIs are `Parser<ArgProvider>`, `get_next_section()`, `parse_length_modifier()`, `parse_index()`, `get_next_arg_value()`, `get_arg_value()`, and `args_to_index()` when index mode is enabled.

## Control flow

The parser scans raw text until `%`, then parses optional positional index, assignment suppression `*`, field width, length modifier, conversion character, and output pointer. For `%[` it parses scan sets, inversion, literal `]`, and ranges into a 256-bit bitset.

## Dependencies

Dependencies include argument lists, ctype helpers, integer parsing, scanf config, and core structs.

## Integration points

It feeds `scanf_main()`, which sends conversion sections to `converter.h` and raw sections to `raw_match()`.

## Risks

Risks include positional-argument replay cost, malformed trailing `%`, unterminated scan sets, implementation-defined range behavior, and all arguments being read as output pointers.

## Test/build signals

Build signals include index-enabled and index-disabled scanf builds. Test signals include widths, suppression, length modifiers, positional arguments, scan sets, inverted sets, ranges, raw text, and malformed formats.
