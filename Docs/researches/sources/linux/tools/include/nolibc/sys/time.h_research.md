# Research: sources/linux/tools/include/nolibc/sys/time.h

## Purpose

`sys/time.h` implements `gettimeofday()` for nolibc on top of `clock_gettime()`.

## Important APIs and Data Structures

Important APIs are `_sys_gettimeofday()` and `gettimeofday()`. The wrapper fills `struct timeval` from a `struct timespec` read from `CLOCK_REALTIME`.

## Control Flow

`_sys_gettimeofday()` ignores the timezone pointer, calls `_sys_clock_gettime(CLOCK_REALTIME, &tp)`, and converts nanoseconds to microseconds when a timeval is provided. `gettimeofday()` applies `__sysret()`.

## Dependencies

The header includes `../nolibc.h`, `../arch.h`, and `../sys.h`, and forward-declares `_sys_clock_gettime()` from `time.h`.

## Integration Points

`time.h` provides `_sys_clock_gettime()` and uses `_sys_gettimeofday()` for `time()`. The header is included by `nolibc.h` and by code needing timeval-based APIs.

## Risks

Timezone behavior is intentionally ignored because non-null timezone use is obsolete/undefined. The forward dependency on `_sys_clock_gettime()` makes include ordering with `time.h` important but handled by the umbrella.

## Test and Build Signals

Signals include checking monotonic plausible realtime values, null timeval calls, timezone argument tolerance, and builds that include `sys/time.h` directly and through `nolibc.h`.
