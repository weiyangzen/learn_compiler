# Research: sources/llvm-project/libc/src/stdio/scanf_core/scanf_main.h

## Purpose

`scanf_main.h` is the central scanf execution loop. It parses format sections, matches literals, dispatches conversions, and returns the assignment count.

## Important APIs/data structures

The main API is `scanf_main(Reader<T> *, const char *__restrict, internal::ArgList &)`. It uses `Parser`, `FormatSection`, `convert()`, and `raw_match()`.

## Control flow

The loop obtains sections until the format is exhausted or a conversion/match fails. Conversion sections are dispatched and increment the assignment count on `READ_OK`, except `%n`. Raw sections are matched directly against the reader.

## Dependencies

Dependencies include `ArgList`, scanf converter dispatch, core structs, parser, reader abstraction, and size types.

## Integration points

It is called by `sscanf`, `vsscanf`, and `vfscanf_internal` with different reader implementations.

## Risks

Risks include discarding specific negative error codes by returning only assignment count in many failure cases, `%n` assignment counting, and stopping behavior on matching failure versus input failure.

## Test/build signals

Build signals are scanf-core compilation. Test signals include assignment counts for mixed conversions, `%n`, literal failures, EOF/error cases, and string versus stream readers.
