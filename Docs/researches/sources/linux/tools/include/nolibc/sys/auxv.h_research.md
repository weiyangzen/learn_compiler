# Research: sources/linux/tools/include/nolibc/sys/auxv.h

## Purpose

`sys/auxv.h` implements `getauxval()` for nolibc runtime builds. It exposes Linux auxiliary-vector entries discovered during `_start_c()`.

## Important APIs and Data Structures

The important API is `getauxval(unsigned long type)`. It scans the weak `_auxv` pointer initialized by `crt.h`, treating the vector as type/value pairs terminated by `0, 0`.

## Control Flow

If `_auxv` is unavailable, `getauxval()` returns zero. Otherwise it walks pairs until it finds the requested type or reaches the terminating pair, then returns the associated value or zero.

## Dependencies

The header includes `../nolibc.h` and, when runtime is enabled, `../crt.h` for `_auxv`.

## Integration Points

`nolibc.h` includes this file. Runtime startup in `crt.h` sets `_auxv`, and programs can use `getauxval()` to read entries such as hardware capabilities or page size.

## Risks

Zero is both a valid-looking return value and the not-found value; unlike full libc, this implementation does not set errno to disambiguate. The API is unavailable when `NOLIBC_NO_RUNTIME` disables startup state.

## Test and Build Signals

Signals include runtime tests for known auxiliary-vector entries, missing-entry behavior, direct inclusion builds, and `NOLIBC_NO_RUNTIME` builds that do not reference `_auxv`.
