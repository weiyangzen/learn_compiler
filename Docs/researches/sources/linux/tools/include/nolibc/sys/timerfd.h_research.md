# Research: sources/linux/tools/include/nolibc/sys/timerfd.h

## Purpose

`sys/timerfd.h` implements nolibc wrappers for Linux timer file descriptors.

## Important APIs and Data Structures

Important APIs are `_sys_timerfd_create()`, `timerfd_create()`, `_sys_timerfd_gettime()`, `timerfd_gettime()`, `_sys_timerfd_settime()`, and `timerfd_settime()`. They use `struct itimerspec` and `TFD_*` constants from Linux timerfd headers.

## Control Flow

`timerfd_create()` directly wraps `__NR_timerfd_create`. The get/set wrappers choose time64 syscall numbers when available and otherwise assert that native old time is already 64-bit before calling the older syscall.

## Dependencies

The header includes `../nolibc.h`, `../sys.h`, `../time.h`, and `<linux/timerfd.h>`.

## Integration Points

It is included by `nolibc.h` and shares the same time64 assertion helpers as POSIX timer wrappers in `time.h`.

## Risks

Time representation must match the kernel ABI. The settime path dereferences `new_value` for compile-time type assertion, so callers must provide a valid pointer for normal use.

## Test and Build Signals

Signals include creating nonblocking timerfds, setting and reading timer expirations, gettime checks, invalid flag errno checks, and time64/non-time64 architecture builds.
