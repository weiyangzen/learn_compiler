# Research: sources/gcc/libiberty/_doprnt.c

## Purpose
This file provides a compatibility implementation of `_doprnt` by parsing a format string and delegating each completed conversion to `fprintf`. It exists for systems that expose or require `_doprnt` semantics but lack a usable native implementation.

## Important APIs/data structures
- `_doprnt(const char *format, va_list ap, FILE *stream)` is the exported entry point.
- Local `specifier[128]` accumulates one normalized `%...conversion` sequence at a time.
- `COPY_VA_INT`, `PRINT_CHAR`, and `PRINT_TYPE` macros encode most of the parser and emission behavior.
- Width bookkeeping uses `wide_width` and `short_width` to distinguish `h`, `l`, and `L` modifiers.

## Control flow
The function walks `format` one character at a time. Plain characters are emitted directly with `putc`. On `%`, it copies flags, width, precision, and length modifiers into `specifier`, resolving `*` width and precision by consuming integers from `va_list` and splicing their absolute values into the string. It then switches on the final conversion character, pulls the matching typed argument from `ap`, appends the conversion specifier, and calls `fprintf(stream, specifier, value)`. Unsupported conversions fall into `abort()`. The return value is the total number of characters printed, or `-1` if an inner `fprintf` fails.

## Dependencies
- Uses `config.h` feature macros such as `HAVE__DOPRNT`, `HAVE_STRING_H`, `HAVE_LONG_LONG`, and `HAVE_LONG_DOUBLE`.
- Depends on `safe-ctype.h` for `ISDIGIT`.
- Relies on libc `fprintf`, `putc`, `strchr`, `sprintf`, `strcat`, `abs`, and `abort`.

## Integration points
- `Makefile.in` lists `_doprnt` under `CONFIGURED_OFILES`, so it is a configure-selected compatibility fallback rather than a guaranteed archive member.
- The file contains a `#ifdef TEST` driver that compares output against `printf`, which documents intended compatibility behavior and can be compiled standalone.
- Any higher-level `vprintf`/`vsprintf` compatibility layer in `libiberty` can select this symbol on older platforms.

## Risks
- The parser supports only a fixed set of conversions and aborts on anything unexpected, which is harsher than many libc implementations.
- `specifier` is a fixed 128-byte stack buffer; extremely large width or precision spellings could overflow it.
- `COPY_VA_INT` uses `abs` on variadic width values, which mirrors negative-width normalization imperfectly compared with full `printf` rules.
- `%n` and other non-listed conversions are unsupported.

## Test/build signals
- `Makefile.in` has an explicit dependency rule for `_doprnt.o` and optional PIC/`noasan` variants.
- The in-file test harness exercises integers, width, precision, strings, floating point, pointers, and literal `%`.
- Being in `CONFIGURED_OFILES` signals it is built when configure decides the platform needs it, and included in `testlib.a` for fallback validation.
