# Research: sources/linux/drivers/firmware/efi/libstub/vsprintf.c

## Purpose

This file provides a compact `vsnprintf()`/`snprintf()` implementation for EFI stub diagnostics and command-line conversion. It supports the formatting subset needed before the full kernel formatter is available, including UTF-16 string conversion.

## Important APIs/Data Structures

- Decimal helpers `put_dec_full4()`, `put_dec_helper4()`, and `put_dec()` avoid expensive 64-bit division.
- `number()` formats base 8, 10, or 16 numbers.
- Parser helpers handle flags, width, precision, length qualifiers, sign extraction, and varargs access.
- `utf16s_utf8nlen()` and `utf16_to_utf32()` support `%ls` conversion to UTF-8.
- `vsnprintf()` supports `%c`, `%s`, `%ls`, `%p`, `%o`, `%x`, `%X`, `%d`, `%i`, and `%u`; `snprintf()` wraps it.

## Control Flow

The formatter walks the format string, copies ordinary characters, parses each conversion, fetches arguments from a copied `va_list`, formats numeric output into a temporary reverse buffer, computes padding/precision, and writes through a bounded `PUTC` macro. UTF-16 strings are length-limited in UTF-8 bytes and emitted as UTF-8 while avoiding partial characters when the output buffer is too small.

## Dependencies

It depends on ctype, compiler helpers, limits, local string functions, kernel integer types, and standard varargs support.

## Integration Points

`efi_printk()` uses this implementation for all stub logs. `efi_convert_cmdline()` uses `%.*ls` to convert LoadOptions into a byte command line. File and graphics diagnostics also depend on `%ls`, numeric, and pointer formatting.

## Risks

The supported format subset is intentionally smaller than the kernel's full formatter; unsupported specifiers cause the formatter to stop early. UTF-16 conversion must avoid buffer overruns and invalid surrogate handling. Varargs copying handles ABI differences, and regressions there would be architecture-specific.

## Test/Build Signals

Build signals include no dependency on full lib/vsprintf in EFI stub links. Runtime checks include formatted EFI logs, `%ls` command-line conversion, pointer/hex diagnostics, truncation behavior, and correct NUL termination for zero and nonzero buffer sizes.
