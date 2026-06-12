# Research: sources/llvm-project/libc/src/stdio/scanf_core/current_pos_converter.h

## Purpose

`current_pos_converter.h` implements scanf `%n`, which stores the number of characters read so far without consuming input or incrementing assignments.

## Important APIs/data structures

The main API is `convert_current_pos(Reader<T> *, const FormatSection &)`, delegating storage to `write_int_with_length()`.

## Control flow

The converter reads `reader->chars_read()`, writes that value using the destination length modifier, and returns `READ_OK` without reading another character.

## Dependencies

Dependencies include scanf converter utilities, core structs, reader abstraction, and size types.

## Integration points

It is selected by `converter.h` for `%n`, and `scanf_main()` explicitly excludes `%n` from the assignment count.

## Risks

Risks include reader character-count accuracy around `ungetc()`, assignment suppression behavior, and destination type truncation.

## Test/build signals

Build signals are scanf converter compilation. Test signals include `%n` before and after other conversions, after whitespace/literal matching, with length modifiers, and with assignment suppression.
