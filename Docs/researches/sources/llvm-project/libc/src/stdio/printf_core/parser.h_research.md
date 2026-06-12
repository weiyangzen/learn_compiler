# Research: sources/llvm-project/libc/src/stdio/printf_core/parser.h

## Purpose

`parser.h` implements printf format-string parsing. It turns literal spans and conversion specifications into `FormatSection` records with flags, width, precision, length modifiers, conversion name, and extracted argument value.

## Important APIs/data structures

Important APIs are `Parser<ArgProvider>`, `get_next_section()`, `parse_flags()`, `parse_length_modifier()`, `parse_index()`, `get_next_arg_value()`, `get_arg_value()`, `args_to_index()`, and type-description helpers used by index mode.

## Control flow

Parsing advances through the format string one section at a time. Literal text becomes a raw section. A conversion parses optional positional index, flags, width or `*`, precision or `.*`, length modifier, conversion character, and then pulls the matching argument from `ArgList`, including special handling for pointers, strings, `%n`, wide characters, fixed point, and floats.

## Dependencies

Dependencies include printf core structs/config, argument lists, integer parsing, type traits, limits, platform type properties, optional fixed-point support, `wint_t`, and errno support for some configurations.

## Integration points

The parser feeds `printf_main()`, which passes each `FormatSection` to the converter dispatch. Positional-argument metadata also integrates with modular/configurable printf builds.

## Risks

Risks include varargs type mismatches, positional-index replay complexity, malformed format recovery, width/precision overflow, disabled-feature configurations, and ABI-sensitive length modifier behavior.

## Test/build signals

Build signals include printf builds with and without index mode, float, fixed-point, bit-int, and wide support. Test signals are parser unit coverage for literals, escaped percent, all flags, width/precision stars, positional arguments, length modifiers, and malformed conversions.
