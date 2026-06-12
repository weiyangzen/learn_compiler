# Research: sources/linux/tools/include/nolibc/arch-arm.h

## Purpose

`arch-arm.h` supplies ARM-specific nolibc syscall and startup glue. It lets nolibc programs make Linux syscalls directly in ARM or Thumb mode without a C library.

## Important APIs/Data Structures

The header defines `__ARCH_WANT_SYS_OLD_SELECT`, Thumb handling macros `_NOLIBC_SYSCALL_REG`, `_NOLIBC_THUMB_SET_R7`, and `_NOLIBC_THUMB_RESTORE_R7`, syscall macros `__nolibc_syscall0()` through `__nolibc_syscall6()`, and a weak `_start()` entry point when `NOLIBC_NO_RUNTIME` is not set.

## Control Flow

Each syscall macro casts arguments to `long`, binds them to `r0` through `r5`, places the syscall number in `r7` or a Thumb-safe swap register, executes `svc #0`, restores Thumb frame-pointer state if needed, and returns `r0`. Startup moves the initial stack pointer into `r0`, branches to `_start_c`, then runs the nolibc entrypoint epilogue.

## Dependencies

The file includes `compiler.h` and `crt.h`. It depends on ARM inline assembly constraints, register variables, and Linux ARM syscall ABI conventions.

## Integration Points

It integrates the generic nolibc syscall wrappers with ARM-specific register ABI and process entry. Higher-level nolibc functions expand to these macros for system calls.

## Risks

Thumb mode with a frame pointer is sensitive because `r7` may hold the frame pointer; the swap sequence must preserve it. Clobber lists and register constraints must match compiler expectations, or syscalls may corrupt state.

## Test/Build Signals

Signals include cross-compiling nolibc tests for ARM and Thumb configurations, running syscall smoke tests such as write, exit, mmap, and select variants, and validating `_start()` reaches `_start_c` with the correct stack pointer.
