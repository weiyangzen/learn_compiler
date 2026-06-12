# Research: sources/linux/arch/nios2/include/asm/syscalls.h

## Purpose
This header provides architecture syscall prototypes and declarations for the Nios II port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_NIOS2_SYSCALLS_H`.
- The file is built around dependencies from `<asm-generic/syscalls.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<asm-generic/syscalls.h>`.

## Integration Points
- It feeds the trap, syscall, and process-management paths in `sources/linux/arch/nios2/kernel/`, including `entry.S`, `ptrace.c`, `signal.c`, and `traps.c`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve macros such as `__ASM_NIOS2_SYSCALLS_H` without needing fallback generic definitions.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
