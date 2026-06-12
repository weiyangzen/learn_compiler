# Research: sources/linux/arch/riscv/include/asm/seccomp.h

## Purpose
Provides RISC-V execution, task-state, or trap/syscall support definitions for `seccomp.h`.

## Important APIs/Data Structures
- Notable constants or macros include `_ASM_SECCOMP_H`, `SECCOMP_ARCH_NATIVE`, `SECCOMP_ARCH_NATIVE_NR`, `SECCOMP_ARCH_NATIVE_NAME`.

## Control Flow
There is no standalone runtime body here. The file influences later control flow by defining macros, types, and compile-time switches that other RISC-V code expands.

## Dependencies
- Explicit includes: `asm/unistd.h`, `asm-generic/seccomp.h`.
- Compile-time behavior is gated by `CONFIG_64BIT`.

## Integration Points
Integrated with trap entry/exit, syscall dispatch, ptrace, task switching, or probe infrastructure depending on the specific header. These definitions are typically pulled into hot paths rather than wrapped behind a separate library boundary.

## Risks
This file influences hot execution paths such as task state, syscalls, signal handling, probing, or context switching. Small ABI or ordering mistakes can produce crashes that are hard to localize.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_64BIT` is enabled and the corresponding RISC-V code paths are compiled or exercised.
