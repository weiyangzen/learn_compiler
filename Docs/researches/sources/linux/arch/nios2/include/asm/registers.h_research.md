# Research: sources/linux/arch/nios2/include/asm/registers.h

## Purpose
This header provides CPU register numbers, status bits, and control-register accessor macros for the Nios II port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Important macros and constants include `_ASM_NIOS2_REGISTERS_H`, `CTL_FSTATUS`, `CTL_ESTATUS`, `CTL_BSTATUS`, `CTL_IENABLE`, `CTL_IPENDING`.
- The file is built around dependencies from `<asm/cpuinfo.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<asm/cpuinfo.h>`.

## Integration Points
- It feeds the trap, syscall, and process-management paths in `sources/linux/arch/nios2/kernel/`, including `entry.S`, `ptrace.c`, `signal.c`, and `traps.c`.
- Assembly entry files such as `sources/linux/arch/nios2/kernel/entry.S` and `head.S` depend on these register identifiers and status-bit definitions.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve macros such as `_ASM_NIOS2_REGISTERS_H`, `CTL_FSTATUS`, `CTL_ESTATUS`, `CTL_BSTATUS`, `CTL_IENABLE`, `CTL_IPENDING` without needing fallback generic definitions.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
