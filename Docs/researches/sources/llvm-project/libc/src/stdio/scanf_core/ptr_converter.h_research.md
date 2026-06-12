# Research: sources/llvm-project/libc/src/stdio/scanf_core/ptr_converter.h

## Purpose

`ptr_converter.h` parses scanf pointer input for `%p`.

## Important APIs/data structures

The main API is `convert_pointer(Reader<T> *, const FormatSection &)`. It recognizes the literal `(nullptr)` or delegates to `convert_int()` for hexadecimal address parsing.

## Control flow

The converter reads characters looking for `(nullptr)` case-insensitively as written by this libc printf pointer converter. A full match writes a null pointer. A partial match fails; no match ungets the first character and parses the input as a hexadecimal integer.

## Dependencies

Dependencies include ctype helpers, scanf core structs, integer converter, reader abstraction, and size types.

## Integration points

It is selected by scanf dispatch for `%p` and mirrors printf `%p` null-pointer spelling.

## Risks

Risks include partial `(nullptr)` consumption without rollback, output pointer type expectations, and platform pointer-width handling through the integer converter.

## Test/build signals

Build signals are scanf converter compilation. Test signals include `(nullptr)`, normal hex pointer strings, partial literal failures, width interactions, and assignment suppression behavior inherited from integer writes.
