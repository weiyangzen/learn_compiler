# Research: sources/linux/tools/include/nolibc/time.h

## Purpose

`time.h` implements nolibc time and timer APIs, with explicit handling for Linux time64 syscall variants.

## Important APIs and Data Structures

Important helpers are `__nolibc_assert_time64_type()` and `__nolibc_assert_native_time64()`. Public APIs include `clock_getres()`, `clock_gettime()`, `clock_settime()`, `clock_nanosleep()`, `difftime()`, `nanosleep()`, `time()`, `timer_create()`, `timer_delete()`, `timer_gettime()`, and `timer_settime()`.

## Control Flow

Each `_sys_clock_*` and `_sys_timer_*` helper chooses the `*_time64` syscall number when available, otherwise asserts native time width before using the legacy syscall. Public wrappers convert errors with `__sysret()`, except `clock_nanosleep()` returns a positive error number as specified.

## Dependencies

The header includes `nolibc.h`, `std.h`, `arch.h`, `types.h`, `sys.h`, `<linux/signal.h>`, and `<linux/time.h>`, and cooperates with `sys/time.h`.

## Integration Points

`sys/time.h`, `sys/timerfd.h`, `poll.h`, and `select.h` share time structures and time64 assumptions. Applications get POSIX-like time APIs through `nolibc.h`.

## Risks

Time32/time64 selection is critical on 32-bit architectures. `clock_nanosleep()` has different error-return semantics than most nolibc wrappers, and `time()` assumes `_sys_gettimeofday()` cannot fail in normal use.

## Test and Build Signals

Signals include clock get/set permission failure tests, nanosleep interruption tests, timer create/set/get/delete tests, `clock_nanosleep()` error-return checks, and 32-bit time64 builds.
