# Research: sources/linux/tools/lib/str_error_r.c

## Purpose
Provides `str_error_r()`, a portable wrapper that presents GNU-style `strerror_r()` return semantics while using the XSI variant that writes into the caller buffer.

## Important APIs/Data Structures
The single API is `char *str_error_r(int errnum, char *buf, size_t buflen)`. It always returns `buf`.

## Control Flow
The function calls `strerror_r(errnum, buf, buflen)`. If an error code is returned, it formats an internal diagnostic into the same buffer, then returns the buffer pointer.

## Dependencies
Includes `string.h`, `stdio.h`, and `linux/string.h`. `_GNU_SOURCE` is undefined before including headers to avoid selecting the GNU `strerror_r()` signature.

## Integration Points
Used by tools code, such as `run-command.c`, that wants a reliable buffer-backed error string across glibc and musl systems.

## Risks
If platform headers still expose the GNU signature, assigning the return value to `int` would be wrong. Very small buffers may truncate the fallback diagnostic. Callers must supply a valid writable buffer.

## Test/Build Signals
Compile on glibc and musl-like environments. Runtime tests should verify valid errno text, invalid errno fallback, and returned pointer identity.
