# Research: sources/linux/include/linux/time.h

## Purpose
Provides kernel time conversion declarations, userspace timespec/itimerspec copy helpers, broken-down calendar time, and 32-bit relative time comparison macros.

## Important APIs/Data Structures
The header declares `sys_tz`, `get_timespec64()`, `put_timespec64()`, `get_itimerspec64()`, `put_itimerspec64()`, `mktime64()`, `clear_itimer()`, `do_utimes()`, `struct tm`, `time64_to_tm()`, and `itimerspec64_valid()`. Macros `time_after32()`, `time_before32()`, and `time_between32()` compare wrapping 32-bit timestamps.

## Control Flow
System calls copy time structures from userspace into `timespec64`, validate them, operate on kernel time, and copy results back. Calendar conversion helpers transform seconds to `struct tm` fields.

## Dependencies
It includes cache/math helpers, `time64.h`, `time32.h`, and VDSO time definitions. POSIX timer support controls `clear_itimer()`.

## Integration Points
Time syscalls, filesystem timestamp updates, interval timers, VDSO-facing definitions, and legacy 32-bit time support use this header.

## Risks
User-copy helpers must validate pointers and nanosecond ranges. 32-bit comparison macros are safe only when compared times are less than about 68 years apart. `struct tm` mirrors userspace semantics but is kernel-local.

## Test/Build Signals
Build with and without POSIX timers. Tests should cover timespec/itimerspec user-copy round trips, invalid nanoseconds, `mktime64()` conversions, `utimes`, and wraparound-safe 32-bit comparisons.
