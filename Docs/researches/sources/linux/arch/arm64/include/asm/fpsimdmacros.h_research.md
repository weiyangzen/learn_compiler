# Research: sources/linux/arch/arm64/include/asm/fpsimdmacros.h

## Purpose
Provides assembly macros for saving/restoring FP/SIMD register state and for encoding SVE/SME instructions on assemblers that may lack native support.

## Important APIs/Data Structures
- Assembly macros: `fpsimd_save`, `fpsimd_restore_fpcr`, `fpsimd_restore`, `_check_general_reg`, `_sve_check_zreg`, `_sve_check_preg`, `_check_num`, `_sme_check_wv`, ....

## Control Flow
The save/restore flow is explicit assembly sequencing over all `q0`-`q31` registers plus `fpsr`/`fpcr`. Additional macros validate register/immediate operands and emit raw instruction encodings for SVE helpers.

## Dependencies
- Direct header dependencies: `<asm/assembler.h>`.

## Integration Points
Consumed by low-level assembly that needs deterministic FP/SIMD state manipulation or portable SVE/SME instruction emission.

## Risks
Because this is raw assembly-state plumbing, off-by-one offsets or wrong encodings would silently corrupt task state or emit invalid instructions.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
