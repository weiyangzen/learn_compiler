# Research: sources/linux/arch/mips/include/asm/addrspace.h

## Purpose
For more details.

## Important APIs/Data Structures
Important macros/constants: _ASM_ADDRSPACE_H, _ATYPE_, _ATYPE32_, _ATYPE64_, _CONST64_, _ACAST32_, _ACAST64_, KSEGX, CSEGX_SIZE, CPHYSADDR, XPHYSADDR, XKUSEG.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as _ASM_ADDRSPACE_H, _ATYPE_, _ATYPE32_, _ATYPE64_, _CONST64_, _ACAST32_, _ACAST64_, KSEGX.

## Dependencies
Direct includes: spaces.h.

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Hardware register assumptions are platform-specific; a wrong constant, mapping, or CPU-feature assumption can produce silent early-boot hangs.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
