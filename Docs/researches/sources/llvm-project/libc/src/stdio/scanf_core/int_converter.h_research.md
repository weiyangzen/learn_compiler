# Research: sources/llvm-project/libc/src/stdio/scanf_core/int_converter.h

## Purpose

`int_converter.h` parses scanf integer conversions for decimal, auto-base, unsigned, octal, hexadecimal, and pointer-style hexadecimal input.

## Important APIs/data structures

The main API is `convert_int(Reader<T> *, const FormatSection &)`. It uses reader get/unget, ctype base digit helpers, max-width handling, overflow tracking, and `write_int_with_length()`.

## Control flow

The converter chooses a base from the conversion, consumes optional sign, handles `0` and `0x` prefixes for auto-base or hexadecimal, parses the longest input item within width using one-character rollback, saturates on overflow to the relevant signed or unsigned maximum, applies sign, and writes the result.

## Dependencies

Dependencies include limits, ctype helpers, scanf converter utilities, core structs, and reader abstraction.

## Integration points

It is selected for `%d`, `%i`, `%u`, `%o`, `%x`, `%X`, and reused by pointer conversion after `(nullptr)` detection fails.

## Risks

Risks include the deliberate scanf-vs-strtol difference for inputs like `0xZZZ`, one-character unget limitations, signed overflow boundaries, max-width edge cases, and writing zero before some matching failures.

## Test/build signals

Build signals are scanf converter compilation. Test signals include every base, signs, prefixes, width limits, overflow saturation, length modifiers, assignment suppression, and invalid prefixes.
