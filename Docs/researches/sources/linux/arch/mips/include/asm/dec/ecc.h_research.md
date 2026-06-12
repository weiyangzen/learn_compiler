# Research: sources/linux/arch/mips/include/asm/dec/ecc.h

## Purpose
Declares architecture-specific constants, macros, inline helpers, and interfaces used by MIPS platform code.

## Important APIs/Data Structures
Key structs/enums/typedefs: pt_regs.
Important macros/constants: __ASM_MIPS_DEC_ECC_H, KN0X_EAR_VALID, KN0X_EAR_CPU, KN0X_EAR_WRITE, KN0X_EAR_ECCERR, KN0X_EAR_RES_27, KN0X_EAR_ADDRESS, KN0X_ESR_VLDHI, KN0X_ESR_CHKHI, KN0X_ESR_SNGHI, KN0X_ESR_SYNHI, KN0X_ESR_VLDLO.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as __ASM_MIPS_DEC_ECC_H, KN0X_EAR_VALID, KN0X_EAR_CPU, KN0X_EAR_WRITE, KN0X_EAR_ECCERR, KN0X_EAR_RES_27, KN0X_EAR_ADDRESS, KN0X_ESR_VLDHI.

## Dependencies
Direct includes: linux/interrupt.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
