# Research: sources/linux/tools/include/nolibc/unistd.h

## Purpose

`unistd.h` provides nolibc's small POSIX utility layer for access checks, sleep helpers, terminal process group setting, and standard descriptor constants.

## Important APIs and Data Structures

Important definitions include `STDIN_FILENO`, `STDOUT_FILENO`, `STDERR_FILENO`, `F_OK`, `X_OK`, `W_OK`, `R_OK`, `_sys_faccessat()`, `faccessat()`, `access()`, `msleep()`, `sleep()`, `usleep()`, and `tcsetpgrp()`.

## Control Flow

`access()` delegates to `faccessat(AT_FDCWD, path, amode, 0)`. Sleep helpers build `struct timeval` values and call `_sys_select()` with no descriptors. `tcsetpgrp()` uses `ioctl(TIOCSPGRP)` with the pid address.

## Dependencies

The header includes `nolibc.h`, `std.h`, `arch.h`, `types.h`, and `sys.h`, and relies on select and ioctl support in the include graph.

## Integration Points

It is included by `nolibc.h`; `stdio.h` uses descriptor constants, and many applications rely on these names for basic POSIX-style code.

## Risks

Sleep helpers use select-based timing and return remaining time only in coarse converted units on interrupted calls. `tcsetpgrp()` depends on ioctl constants being available for the target architecture.

## Test and Build Signals

Signals include access permission tests, sleep duration/interruption tests, descriptor constant compile checks, and terminal ioctl tests where a controlling terminal is available.
