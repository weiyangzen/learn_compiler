# Research: sources/gcc/libgfortran/intrinsics/time_1.h

## Purpose
Provides the portability layer for libgfortran timing intrinsics, including CPU-time collection, realtime clock access, and a fallback `localtime_r`.

## Important APIs and Data Structures
- `localtime_r(...)`: inline fallback wrapper when the platform lacks the re-entrant libc version.
- `gf_cputime(...)`: inline helper returning user/system CPU time with the best available host API.
- `gf_gettime(...)`: inline helper returning realtime seconds and microseconds since the epoch.

## Control Flow
The header selects implementations through compile-time feature tests. For CPU time it prefers `getrusage`, then `times`, then `clock_gettime` on process/thread CPU clocks, and finally `clock()`. On MinGW it uses `GetProcessTimes`. For realtime wall-clock time it prefers `clock_gettime(CLOCK_REALTIME)`, then `gettimeofday`, then `time(NULL)`. The fallback `localtime_r` copies out of `localtime` when necessary.

## Dependencies
- System headers such as `<unistd.h>`, `<errno.h>`, `<sys/time.h>`, `<time.h>`, `<sys/resource.h>`, `<sys/times.h>`, and Windows `<windows.h>`.
- Numerous autoconf-style feature macros controlling availability.

## Integration Points
Included by `system_clock.c` and other timing intrinsics. Because everything is inline, the header influences generated code directly in each including translation unit.

## Risks
- The fallback `localtime_r` is only as thread-safe as the host `localtime`.
- Tick-to-microsecond conversions in `times()` and `clock()` paths trade precision for portability.
- Inline header logic can create subtle ODR-like divergence if different translation units see different feature macros.

## Test/Build Signals
This header’s main signals are compile-time path selection and runtime consistency across platforms. Coverage should include the preferred APIs and at least one fallback path, especially around error returns and microsecond resolution.
