# Research: sources/linux/arch/mips/include/asm/asmmacro-32.h

## Purpose
Declares architecture-specific constants, macros, inline helpers, and interfaces used by MIPS platform code.

## Important APIs/Data Structures
Important macros/constants: _ASM_ASMMACRO_32_H.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as _ASM_ASMMACRO_32_H.

## Dependencies
Direct includes: asm/asm-offsets.h, asm/regdef.h, asm/fpregdef.h, asm/mipsregs.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
