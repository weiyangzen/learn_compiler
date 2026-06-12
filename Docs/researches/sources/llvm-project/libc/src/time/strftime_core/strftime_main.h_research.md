# Research: sources/llvm-project/libc/src/time/strftime_core/strftime_main.h

## Purpose
Provides the generic `strftime` engine that parses a format string and writes each section into a configured printf-core writer.

## Important APIs/Data Structures
`strftime_main<WriteMode>(Writer*, const char*, const tm*)` returns `ErrorOr<size_t>` and composes `Parser` with `convert()`.

## Control Flow
It iterates `Parser::get_next_section()` until an empty raw span marks format termination, converts each section, returns an `Error` on negative writer status, and otherwise returns the writer character count.

## Dependencies
Direct includes are `hdr/types/struct_tm.h`, `src/__support/error_or.h`, `src/__support/macros/config.h`, `src/stdio/printf_core/writer.h`, `src/time/strftime_core/converter.h`, `src/time/strftime_core/core_structs.h`, `src/time/strftime_core/parser.h`.

## Integration Points
Integrated by nearby libc entrypoints and build targets that include `sources/llvm-project/libc/src/time/strftime_core/strftime_main.h`; callers rely on the declared namespace/API contract rather than a standalone executable.

## Risks
The end condition relies on parser behavior for empty raw strings. Buffer overflow semantics are delegated to writer mode, so callers must select the correct `Writer`/buffer wrapper.

## Test/Build Signals
Build signals are successful compilation of targets including `sources/llvm-project/libc/src/time/strftime_core/strftime_main.h` and focused libc tests that exercise the covered API paths and edge cases.
