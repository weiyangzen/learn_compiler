# Research: sources/linux/tools/include/nolibc/sys.h

## Purpose

`sys.h` is nolibc's broad syscall wrapper header for Linux man(2)-style APIs. It defines the raw-to-public wrapper pattern used throughout nolibc.

## Important APIs and Data Structures

The central helper is `__sysret(arg)`, which converts negative syscall returns into `errno` plus `-1`. The header also defines `__nolibc_enosys()` and many `_sys_*` plus public wrappers for filesystem, process, descriptor, uid/gid, link, seek, read/write, fork/exec, and other core syscall families.

## Control Flow

Each operation is implemented as a raw `_sys_*` function that calls an architecture `__nolibc_syscallN()` macro and a public function that applies libc-like error semantics. Many wrappers choose newer syscalls such as `*at`, `statx`, or time64 variants when available and fall back to older syscall numbers otherwise.

## Dependencies

The header includes `nolibc.h`, `std.h`, Linux UAPI headers for syscall numbers and constants, plus `errno.h`, `stdarg.h`, and `types.h`.

## Integration Points

Nearly every higher-level nolibc header uses `sys.h` for raw syscall helpers, including stdio, stdlib, unistd, fcntl, dirent, time, poll, and sys subheaders.

## Risks

The wrapper layer must preserve both kernel ABI and libc-facing semantics. Pointer returns, architecture-specific syscall availability, fallback paths, and errno conversion are common sources of subtle bugs.

## Test and Build Signals

Signals include broad nolibc syscall selftests, cross-architecture compilation, success and failure errno checks, fallback coverage for missing syscall numbers, and static `-nostdlib` binary tests.
