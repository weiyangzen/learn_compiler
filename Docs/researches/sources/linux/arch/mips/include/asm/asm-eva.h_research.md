# Research: sources/linux/arch/mips/include/asm/asm-eva.h

## Purpose
For more details.

## Important APIs/Data Structures
Important macros/constants: __ASM_ASM_EVA_H, kernel_cache, kernel_pref, kernel_ll, kernel_sc, kernel_lw, kernel_lwl, kernel_lwr, kernel_lh, kernel_lb, kernel_lbu, kernel_sw.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as __ASM_ASM_EVA_H, kernel_cache, kernel_pref, kernel_ll, kernel_sc, kernel_lw, kernel_lwl, kernel_lwr.

## Dependencies
This file has no C include list of its own; its dependencies are implicit in the kbuild, assembler-preprocessor, or FIT tooling stage that consumes it.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
