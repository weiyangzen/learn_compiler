# Research: sources/linux/tools/include/nolibc/arch-sh.h

## Purpose

`arch-sh.h` supplies the SuperH-specific nolibc syscall ABI and startup bridge. It is the architecture leaf selected when the compiler defines `__sh__`.

## Important APIs and Data Structures

The key APIs are `__nolibc_syscall0()` through `__nolibc_syscall6()` and the weak `_start_wrapper()` runtime entry. The syscall macros bind the syscall number to `r3`, arguments to `r4`, `r5`, `r6`, `r7`, `r0`, and `r1`, and return the value left in `r0`.

## Control Flow

Each syscall macro initializes fixed register variables and executes `trapa #31` with memory and condition-code clobbers. When runtime startup is enabled, `_start_wrapper()` emits a real `_start` symbol, moves the initial stack pointer into `r4`, branches to `_start_c()`, and relies on the common CRT path to call `main()`.

## Dependencies

The header depends on `compiler.h` for entrypoint and stack-protector attributes and `crt.h` for `_start_c()` and the common runtime contract.

## Integration Points

`arch.h` includes this file for SuperH targets, and all higher-level nolibc syscall wrappers in `sys.h` and sibling headers depend on the `__nolibc_syscallN()` macros defined here.

## Risks

The fifth argument and return value both use `r0`, so register constraints and inline assembly ordering are delicate. Startup code must avoid a C prologue corrupting the stack pointer before it is passed to `_start_c()`.

## Test and Build Signals

Signals include building nolibc selftests for `__sh__`, verifying syscall wrappers return expected values, and confirming a static nolibc binary reaches `main()` with correct `argc`, `argv`, `envp`, and auxiliary-vector discovery.
