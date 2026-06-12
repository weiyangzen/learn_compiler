# Research: sources/llvm-project/libc/src/stdio/printf_core/write_int_converter.h

## Purpose

`write_int_converter.h` implements printf `%n`, which writes the number of characters produced so far through a caller-provided pointer.

## Important APIs/data structures

The main API is `convert_write_int(Writer<write_mode> *, const FormatSection &)`. It reads `writer->get_chars_written()` and writes to the pointer type selected by `LengthModifier`.

## Control flow

The converter optionally rejects null pointers, obtains the current formatted-character count, switches on the length modifier, casts `conv_val_ptr` to the target integer pointer type, stores the count, and emits no output bytes.

## Dependencies

Dependencies are printf core structures, the writer, integer types, and configuration macros controlling null-pointer checks and bit-int support.

## Integration points

It is selected by printf converter dispatch for `%n` unless write-int conversion is disabled. Parser support must pass a pointer in `conv_val_ptr` instead of a raw value.

## Risks

Risks include null pointer writes when checks are disabled, truncation when the count exceeds the destination type, and nonstandard treatment of some length modifiers.

## Test/build signals

Build signals are `%n`-enabled printf builds. Test signals include all length modifiers, zero output before `%n`, truncated string-output modes where counted bytes still reflect attempted output, and null-pointer error mapping.
