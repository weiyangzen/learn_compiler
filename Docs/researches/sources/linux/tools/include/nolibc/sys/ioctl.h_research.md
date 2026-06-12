# Research: sources/linux/tools/include/nolibc/sys/ioctl.h

## Purpose

`sources/linux/tools/include/nolibc/sys/ioctl.h` provides the nolibc wrapper layer for `ioctl(fd, cmd, arg)`. It gives small freestanding programs a libc-shaped entry point while still delegating directly to Linux syscalls.

## Important APIs and Data Structures

The important API surface is ``ioctl(fd, cmd, arg)`` plus the internal raw helper ``_sys_ioctl()``. The internal helper returns raw syscall results, while the public wrapper applies `__sysret()` so negative kernel errno values become `-1` with `errno` set. `ioctl` is exposed as a macro so the third argument is cast to `unsigned long` before the syscall.

## Control Flow

Callers enter the public wrapper, which normalizes arguments when needed, calls the `_sys_*` helper, and then maps the result through nolibc error handling. The `_sys_*` helper selects the appropriate `__NR_*` number and invokes the architecture-provided `__nolibc_syscallN()` macro.

## Dependencies

The header depends on `../nolibc.h` for the global include graph, `../sys.h` for `__sysret()` and syscall macros, and Linux UAPI headers for constants and structures used by the wrapped syscall family.

## Integration Points

This file is pulled in by `nolibc.h`, so applications can include the standard-looking header or the nolibc umbrella. It integrates with `arch.h` syscall assembly, `errno.h`, `types.h`, and the relevant Linux UAPI definitions.

## Risks

The main risk is ABI drift between the wrapper signature and the kernel syscall ABI. Pointer-returning calls require special error checks, time-related calls must select the right time64 syscall, and variadic or flag-heavy APIs need exact argument promotion.

## Test and Build Signals

Build signals include compiling nolibc test programs that include this header directly and through `nolibc.h`. Runtime signals include successful syscall execution, correct `errno` on failure paths, and matching behavior across architectures that expose different syscall numbers or fallback variants.
