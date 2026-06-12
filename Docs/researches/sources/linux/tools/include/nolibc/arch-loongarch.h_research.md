# Research: sources/linux/tools/include/nolibc/arch-loongarch.h

## Purpose

`arch-loongarch.h` implements LoongArch-specific nolibc syscall wrappers and startup glue. It enables direct Linux syscalls without libc on LoongArch targets.

## Important APIs/Data Structures

The file defines `_NOLIBC_SYSCALL_CLOBBERLIST`, syscall macros `__nolibc_syscall0()` through `__nolibc_syscall6()`, and a weak `_start()` runtime entry point when enabled.

## Control Flow

Syscall macros place the syscall number in `a7`, arguments in `a0` through `a5`, execute `syscall 0`, and return the value in `a0`. The clobber list marks temporary registers `$t0` through `$t8` and memory. Startup moves `$sp` to `$a0`, branches to `_start_c`, and runs the epilogue.

## Dependencies

The header includes `compiler.h` and `crt.h`. It depends on LoongArch register names, inline assembly, and Linux LoongArch syscall ABI behavior.

## Integration Points

It plugs into nolibc's generic syscall and CRT layers for LoongArch. Common nolibc headers call these macros indirectly through generic syscall wrappers.

## Risks

The clobber list must remain aligned with the architecture ABI and compiler register naming. As with other nolibc arch files, raw negative syscall returns must be handled by upper layers.

## Test/Build Signals

Signals include LoongArch cross-compile header checks, nolibc syscall tests for zero through six arguments, and executable startup tests confirming `_start_c` is reached with the stack pointer argument.
