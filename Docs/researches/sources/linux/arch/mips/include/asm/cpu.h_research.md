# Research: sources/linux/arch/mips/include/asm/cpu.h

## Purpose
Declares architecture-specific constants, macros, inline helpers, and interfaces used by MIPS platform code.

## Important APIs/Data Structures
Key structs/enums/typedefs: cpu_type_enum.
Important macros/constants: _ASM_CPU_H, PRID_OPT_MASK, PRID_COMP_MASK, PRID_COMP_LEGACY, PRID_COMP_MIPS, PRID_COMP_BROADCOM, PRID_COMP_ALCHEMY, PRID_COMP_SIBYTE, PRID_COMP_SANDCRAFT, PRID_COMP_NXP, PRID_COMP_TOSHIBA, PRID_COMP_LSI.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as _ASM_CPU_H, PRID_OPT_MASK, PRID_COMP_MASK, PRID_COMP_LEGACY, PRID_COMP_MIPS, PRID_COMP_BROADCOM, PRID_COMP_ALCHEMY, PRID_COMP_SIBYTE.

## Dependencies
Direct includes: linux/bits.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
