# Research: sources/linux/tools/include/nolibc/poll.h

## Purpose

`poll.h` implements nolibc's `poll()` wrapper using the Linux `ppoll` syscall family.

## Important APIs and Data Structures

Important APIs are `_sys_poll()` and `poll()`. The wrapper consumes `struct pollfd` and poll event constants from `<linux/poll.h>`.

## Control Flow

`_sys_poll()` converts a millisecond timeout into a kernel timespec when the timeout is nonnegative, chooses `__NR_ppoll_time64` when available or `__NR_ppoll` otherwise, and passes no signal mask. `poll()` maps the raw result through `__sysret()`.

## Dependencies

The header includes `nolibc.h`, `arch.h`, `sys.h`, `<linux/poll.h>`, and `<linux/time.h>`.

## Integration Points

It is included by `nolibc.h` and gives event-loop style tools access to descriptor readiness through the same syscall assembly used by other nolibc wrappers.

## Risks

Timeout conversion must preserve negative infinite waits and avoid time32 overflow on 32-bit targets. The wrapper deliberately uses `ppoll` semantics with a null signal mask rather than a separate legacy `poll` syscall.

## Test and Build Signals

Signals include readiness tests on pipes, timeout tests for zero, positive, and negative values, error tests for bad file descriptors, and builds on time64 and non-time64 syscall configurations.
