# Research: sources/linux/tools/include/nolibc/arch-m68k.h

## Purpose

`arch-m68k.h` supplies Motorola 68000-family nolibc syscall wrappers and startup code. It adapts the generic nolibc interface to the m68k Linux syscall ABI.

## Important APIs/Data Structures

The file defines `_NOLIBC_SYSCALL_CLOBBERLIST`, `__nolibc_syscall0()` through `__nolibc_syscall6()`, and a weak `_start()` entry point when runtime startup is enabled.

## Control Flow

Each syscall macro puts the syscall number in `d0`, arguments in `d1` through `d5` and then `a0` for the sixth argument, executes `trap #0`, and returns `d0`. Startup pushes the stack pointer value and jumps to `_start_c`, then invokes the entrypoint epilogue.

## Dependencies

The header includes `compiler.h` and `crt.h`. It depends on m68k inline assembly, data/address register constraints, and Linux m68k trap-based syscall semantics.

## Integration Points

It integrates m68k with nolibc's common syscall wrappers and CRT startup path. Higher-level nolibc calls expand into these architecture macros.

## Risks

The sixth argument uses address register `a0`, so calling convention details are easy to break. Startup stack manipulation is architecture-specific and must match what `_start_c` expects.

## Test/Build Signals

Signals include m68k cross-compile syntax checks, nolibc tests covering all syscall arities, and runtime smoke tests for process startup and basic syscalls on an emulator or target.
