# Research: sources/linux/arch/alpha/include/asm/unistd.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `unistd.h` for in-kernel consumers.

## Important APIs/Data Structures
- Important macros/constants: `_ALPHA_UNISTD_H, NR_syscalls, __ARCH_WANT_NEW_STAT, __ARCH_WANT_OLD_READDIR, __ARCH_WANT_STAT64, __ARCH_WANT_SYS_GETHOSTNAME, __ARCH_WANT_SYS_FADVISE64, __ARCH_WANT_SYS_GETPGRP`.

## Control Flow
- Macro definitions such as `_ALPHA_UNISTD_H, NR_syscalls, __ARCH_WANT_NEW_STAT, __ARCH_WANT_OLD_READDIR` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `uapi/asm/unistd.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `_ALPHA_UNISTD_H, NR_syscalls, __ARCH_WANT_NEW_STAT`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
