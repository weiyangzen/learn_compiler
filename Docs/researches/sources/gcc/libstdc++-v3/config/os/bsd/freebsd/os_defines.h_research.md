# Research: sources/gcc/libstdc++-v3/config/os/bsd/freebsd/os_defines.h

## Purpose
Applies FreeBSD-wide C99 feature-availability macros and a `read(2)` size guard.

## Important APIs/Data Structures
- Defines `_GLIBCXX_USE_C99_STDIO`, `_GLIBCXX_USE_C99_STDLIB`, `_GLIBCXX_USE_C99_WCHAR`, `_GLIBCXX_USE_C99_DYNAMIC`, long-long/transcendental checks, and `_GLIBCXX_MAX_READ_SIZE`.

## Control Flow
- No runtime logic.

## Dependencies
- Depends on `<sys/cdefs.h>`, `_XOPEN_SOURCE`, and FreeBSD visibility macros.

## Integration Points
- Affects broader standard-library feature assumptions beyond locale code.

## Risks
- Feature-detection mistakes can expose declarations that libc does not really support.

## Test/Build Signals
- Compile coverage under multiple feature-test macro settings is the main signal.
