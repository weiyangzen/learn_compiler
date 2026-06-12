# Research: sources/linux/tools/include/nolibc/signal.h

## Purpose

`signal.h` provides nolibc's minimal signal helper surface. Its main implemented function is `raise()`.

## Important APIs and Data Structures

The key API is weak `raise(int signal)`, which sends a signal to the current process. It uses `_sys_kill()` and `_sys_getpid()` from the syscall layer.

## Control Flow

`raise()` obtains the current process id with `_sys_getpid()` and calls `_sys_kill(pid, signal)`, returning the raw syscall-style result through the public function implementation.

## Dependencies

The header includes `nolibc.h`, `std.h`, `arch.h`, `types.h`, and `sys.h`.

## Integration Points

It is included by `nolibc.h`, and `stdlib.h` uses signal support for `abort()` by sending `SIGABRT` to the current process.

## Risks

This is a small subset of `<signal.h>` and does not implement handlers, masks, or signal sets. Error conversion is limited by the weak direct implementation.

## Test and Build Signals

Signals include compiling programs that call `raise()`, verifying `abort()` reaches SIGABRT behavior, and checking invalid signal paths on supported architectures.
