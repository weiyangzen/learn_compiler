# Research: sources/gcc/libiberty/gettimeofday.c

## Purpose
Provides a minimal compatibility implementation of `gettimeofday`.

## Important APIs/Data Structures
Exports `gettimeofday(struct timeval *tp, void *tz)`. No custom data structures are defined.

## Control Flow
The function aborts if `tz` is non-NULL, sets `tv_usec` to zero, and fills `tv_sec` using `time()`. It returns `0` on success or `-1` if `time()` fails.

## Dependencies
Depends on `time.h`, `sys/time.h`, `config.h`, and `libiberty.h` for the `abort` declaration path.

## Integration Points
Acts as a bare fallback for code that only needs second-resolution wall-clock time through a `gettimeofday`-shaped interface.

## Risks
Microsecond precision is fabricated as zero, and the function does not support timezone arguments at all. Callers expecting full POSIX semantics may behave incorrectly.

## Test/Build Signals
This file is tiny and has no self-tests. Compatibility problems would show up as semantic mismatches rather than build failures.
