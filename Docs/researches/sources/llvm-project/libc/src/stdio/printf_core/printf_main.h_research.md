# Research: sources/llvm-project/libc/src/stdio/printf_core/printf_main.h

## Purpose

`printf_main.h` is the central printf execution loop. It parses a format string, dispatches conversions, writes output, and returns either the byte count or an error.

## Important APIs/data structures

The main APIs are `printf_main_modular()` and `printf_main()`, templated on `WriteMode`. They use `Parser<internal::ArgList>`, `FormatSection`, `convert()`, and `Writer<write_mode>`.

## Control flow

The function constructs a parser, loops over `get_next_section()` until the raw string is empty, writes raw text directly, dispatches conversion sections to `convert()`, and converts negative writer/converter results into `Error` values. `printf_main()` may emit the modular float-link relocation before delegating.

## Dependencies

Dependencies include `ArgList`, `ErrorOr`, printf converter dispatch, core structs, parser, writer, and compile-time printf configuration.

## Integration points

All public printf wrappers call this layer through an appropriate writer buffer: drop-overflow for string output, flushing for file output, and resizing for `vasprintf`.

## Risks

Risks include error sign convention mistakes, incorrect termination on empty format sections, and mismatched modular versus non-modular behavior.

## Test/build signals

Build signals are successful instantiation for all write modes. Test signals include raw text, mixed conversions, conversion failures returning errors, and correct character counts independent of truncation mode.
