# Research: sources/llvm-project/libc/src/stdio/printf_core/strerror_converter.h

## Purpose

`strerror_converter.h` implements the GNU-style printf `%m` conversion, which formats the current errno value without consuming a varargs argument.

## Important APIs/data structures

The key API is `convert_strerror(Writer<write_mode> *, const FormatSection &)`. It uses `get_error_string()`, `try_get_errno_name()`, `convert_string()`, and `convert_int()` through a copied `FormatSection`.

## Control flow

Normal form maps the errno number in `conv_val_raw` to an error message and formats it as a string. Alternate form tries to print the errno macro name, and falls back to signed decimal integer formatting when no name is available.

## Dependencies

Dependencies include error-to-string support, printf core structures, integer conversion, string conversion, and the writer.

## Integration points

The printf converter dispatch selects this file for `%m` when strerror support is not disabled. Parser support must populate the errno value into the `FormatSection`.

## Risks

Risks include errno-name table differences, special handling for errno zero, precision/width effects after delegation, and disabled-feature builds where `%m` is not available.

## Test/build signals

Build signals are configurations with `%m` enabled. Test signals include known errno names/messages, unknown errno fallback, alternate form, errno zero, width, precision, and left justification.
