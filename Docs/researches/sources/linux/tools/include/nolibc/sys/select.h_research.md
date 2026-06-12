# Research: sources/linux/tools/include/nolibc/sys/select.h

## Purpose

`sys/select.h` provides nolibc `fd_set` support and a `select()` wrapper implemented via `pselect6`.

## Important APIs and Data Structures

Important definitions are `FD_SETSIZE`, `fd_set`, `FD_CLR()`, `FD_SET()`, `FD_ISSET()`, `FD_ZERO()`, `_sys_select()`, and `select()`.

## Control Flow

The `FD_*` macros manipulate bitsets sized for `FD_SETSIZE`. `_sys_select()` converts `struct timeval` microseconds to a kernel timespec, chooses `__NR_pselect6_time64` when available or `__NR_pselect6` otherwise, and passes a null signal-mask argument. `select()` applies `__sysret()`.

## Dependencies

The header includes `../nolibc.h`, `<linux/time.h>`, and `<linux/unistd.h>`, and uses `struct timeval` from nolibc types.

## Integration Points

`unistd.h` implements `sleep()`, `msleep()`, and `usleep()` on top of `_sys_select()`. The header is also exposed through the nolibc umbrella for descriptor readiness.

## Risks

The fd macros only guard against negative fds, not fds above `FD_SETSIZE`, so callers must respect the fixed set size. Timeout conversion must handle 32-bit time safely.

## Test and Build Signals

Signals include bitset macro tests, pipe readiness tests, timeout tests, sleep helper tests, and time64/non-time64 builds.
