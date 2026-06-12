# Research: sources/linux/arch/mips/include/asm/compiler.h

## Purpose
For more details.

## Important APIs/Data Structures
Important macros/constants: _ASM_COMPILER_H, barrier_before_unreachable, GCC_OFF_SMALL_ASM, MIPS_ISA_LEVEL, MIPS_ISA_ARCH_LEVEL, MIPS_ISA_LEVEL_RAW, MIPS_ISA_ARCH_LEVEL_RAW.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as _ASM_COMPILER_H, barrier_before_unreachable, GCC_OFF_SMALL_ASM, MIPS_ISA_LEVEL, MIPS_ISA_ARCH_LEVEL, MIPS_ISA_LEVEL_RAW, MIPS_ISA_ARCH_LEVEL_RAW.

## Dependencies
This file has no C include list of its own; its dependencies are implicit in the kbuild, assembler-preprocessor, or FIT tooling stage that consumes it.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Hardware register assumptions are platform-specific; a wrong constant, mapping, or CPU-feature assumption can produce silent early-boot hangs.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
