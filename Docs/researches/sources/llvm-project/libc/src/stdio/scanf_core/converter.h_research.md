# Research: sources/llvm-project/libc/src/stdio/scanf_core/converter.h

## Purpose

`converter.h` dispatches parsed scanf conversions to the concrete conversion functions and implements literal/whitespace matching.

## Important APIs/data structures

Important APIs are `convert(Reader<T> *, const FormatSection &)` and `raw_match(Reader<T> *, cpp::string_view)`. It dispatches to string, integer, float, current-position, and pointer converters.

## Control flow

`convert()` switches on `conv_name`, consumes leading whitespace for conversions that require it, handles `%%` through raw matching, and delegates actual assignment parsing. `raw_match()` compares literal format text to reader input, treating any whitespace in the format as matching any amount of input whitespace, then ungets the first nonmatching or extra character.

## Dependencies

Dependencies include string views, ctype helpers, scanf core structs, reader abstraction, and all concrete converter headers, with float conversion guarded by configuration.

## Integration points

It is called by `scanf_main()` for every conversion section and raw section, making it the central dispatch point between parser output and reader consumption.

## Risks

Risks include single-character unget assumptions, whitespace consumption differences from the C standard, disabled-float behavior, and returning matching failures without incrementing assignments.

## Test/build signals

Build signals are converter target compilation with float enabled and disabled. Test signals include literal matching, whitespace matching, `%%`, each conversion family, and early matching failure.
