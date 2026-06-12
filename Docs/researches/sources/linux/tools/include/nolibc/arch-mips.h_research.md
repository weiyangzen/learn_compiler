# Research: sources/linux/tools/include/nolibc/arch-mips.h

## Purpose

`arch-mips.h` implements MIPS nolibc syscall and startup support across O32, N32, and N64 ABI variants. It handles MIPS-specific register conventions, stack reservation, delayed-slot concerns, and error reporting.

## Important APIs/Data Structures

The file checks `_ABIO32`, `_ABIN32`, or `_ABI64`, defines clobber and stack-reservation macros, implements `__nolibc_syscall0()` through `__nolibc_syscall6()`, and defines the MIPS startup symbol `__start()` when runtime support is enabled.

## Control Flow

Syscalls place the number in `v0`, arguments in `a0` through `a3` and then either stack or additional argument registers depending on ABI, execute `syscall`, and use `a3` as the error indicator. If `a3` reports an error, the wrapper returns the negated `v0` value. Startup moves `$sp` into `$a0`, reserves O32 argument save space, loads `_start_c` into `$t9`, handles 64-bit address construction for `_ABI64`, and jumps via `jalr`.

## Dependencies

The header includes `compiler.h` and `crt.h`. It depends on MIPS ABI predefines, inline assembly register aliases or numeric register names, and Linux MIPS syscall conventions.

## Integration Points

It integrates generic nolibc with MIPS ABI variants and is selected by nolibc's architecture dispatch. The special `__start` symbol matches MIPS startup expectations.

## Risks

ABI divergence is the main risk: O32 stack arguments and save area differ from N32/N64 register arguments. Compiler and assembler disagreement over register aliases is handled partly by numeric names, but changes remain fragile.

## Test/Build Signals

Signals include separate O32, N32, and N64 cross-builds, syscall tests covering five- and six-argument calls, errno-path tests, and startup tests that verify `_start_c` is reached through `$t9`.
