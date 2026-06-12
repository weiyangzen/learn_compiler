# Research: sources/gcc/libiberty/strtoll.c

## Purpose
Supplies a `long long` analogue of `strtol` for hosts where `HAVE_LONG_LONG` is available but libc coverage may still be incomplete.

## Important APIs/Data Structures
Public API: `llong_type strtoll (const char *nptr, char **endptr, int base)`. The file defines `ullong_type`/`llong_type` typedefs and local fallback macros for `ULLONG_MAX`, `LLONG_MAX`, and `LLONG_MIN`.

## Control Flow
The parser structure is the same as `strtol.c`: skip space, parse sign, auto-detect base, accumulate digits, and pre-detect overflow using `cutoff`/`cutlim`. On overflow it clamps to `LLONG_MIN` or `LLONG_MAX` and sets `errno = ERANGE`. The whole definition is compiled only under `HAVE_LONG_LONG`.

## Dependencies
Includes `config.h`, limit headers, `errno.h`, and `safe-ctype.h`. The implementation is gated by `HAVE_LONG_LONG`.

## Integration Points
This is the signed 64-bit member of the integer conversion family tested by `test-strtol.c`. It mirrors the shape of the `strtol` code to keep behavior aligned across widths.

## Risks
Like `strtol.c`, it ignores locale and trusts callers to provide a valid base. Duplicate logic across the integer family means any bug fix must be propagated manually. When `HAVE_LONG_LONG` is absent, the file contributes no symbol at all.

## Test/Build Signals
`test-strtol.c` includes long-long cases under `HAVE_LONG_LONG` and size-specific overflow probes under `SIZEOF_LONG_LONG == 8`.
