# Research: sources/gcc/libssp/stpcpy-chk.c

## Purpose
Implements `__stpcpy_chk`, the checked backend for `stpcpy`, preserving its return-a-pointer-to-terminator behavior while validating destination capacity.

## Important APIs/data structures
- `char *__stpcpy_chk(char *dest, const char *src, size_t slen)`.
- Uses `strlen(src)` to compute the exact string payload length.
- Performs the copy with `memcpy(dest, src, len + 1)` and returns `... + len`.

## Control flow
The wrapper measures the source string length excluding the terminator. If `len >= slen`, the destination does not have room for the full string plus terminator and the function aborts. Otherwise it copies `len + 1` bytes, preserving the trailing null, and returns a pointer to the last copied non-null character position.

## Dependencies
Depends on `config.h`, `<ssp/ssp.h>`, `<string.h>`, and the shared abort symbol `__chk_fail()`.

## Integration points
`ssp/string.h` rewrites fortified `stpcpy` calls to `__builtin___stpcpy_chk`, which can resolve here in libssp builds. The implementation mirrors `strcpy-chk.c` but adapts the return value to `stpcpy` semantics.

## Risks
The upfront `strlen` scan assumes `src` is a valid NUL-terminated string. If the source is malformed, behavior falls back to ordinary libc undefined behavior before any bound check can help.

## Test/build signals
Expected signals are successful copies with a return pointer equal to `dest + strlen(src)` and guaranteed aborts when the destination bound is exactly equal to or smaller than the source length.
