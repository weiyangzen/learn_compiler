# Research: sources/gcc/libiberty/vsnprintf.c

## Purpose
Implements a portable `vsnprintf` by formatting into an allocated full string first and then truncating/copying into the caller buffer.

## Important APIs/Data Structures
Exported API: `int vsnprintf (char *s, size_t n, const char *format, va_list ap)`. Test-only helpers include `CLEAR`, `VERIFY`, `checkit`, and a stand-alone `main` under `#ifdef TEST`.

## Control Flow
The routine calls `vasprintf` to obtain the complete formatted string, returns `-1` if allocation or formatting failed, computes the produced length with `strlen`, and then either copies the full string including its terminator or truncates to `n - 1` bytes and writes a final NUL when `n > 0`. It always frees the temporary buffer before returning the full would-have-been length.

## Dependencies
Includes `config.h`, `ansidecl.h`, `stdarg.h`, optional `string.h`, optional `stdlib.h`, and `libiberty.h`. It depends directly on a working `vasprintf`.

## Integration Points
This file converts the allocation-oriented `vasprintf` layer into a bounded-buffer API with C99-like return semantics, making it useful for clients that cannot or do not want to manage heap strings.

## Risks
The implementation pays an allocation cost for every call and duplicates the full output even when the caller only wants a short prefix. Correctness depends on `vasprintf` and the estimator beneath it. If a system's `strlen` or `memcpy` semantics are exotic, truncation logic would follow suit.

## Test/Build Signals
The file contains a good `#ifdef TEST` harness that verifies return values and buffer contents across multiple buffer sizes, including `n == 0`.
