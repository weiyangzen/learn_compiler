# Research: sources/linux/arch/x86/math-emu/reg_convert.c

## Purpose
Provides the helper that converts an `FPU_REG` into the emulator’s explicit 16-bit-exponent form, primarily to make denormal-aware arithmetic and comparisons simpler.

## Important APIs/Data Structures
- Exports `FPU_to_exp16(FPU_REG const *a, FPU_REG *x)`.
- Operates directly on `FPU_REG` significand and exponent fields and returns the operand sign.

## Control Flow
- Copies the 64-bit significand from the source into the destination.
- Rewrites the exponent into 16-bit internal form with `setexponent16()`.
- If the exponent is `EXP_UNDER`, distinguishes pseudodenormals from true denormals: pseudodenormals just get exponent adjustment, while true denormals are normalized with `FPU_normalize_nuo()`.
- Validates that the destination significand has its explicit top bit set and raises an internal exception if not.

## Dependencies
- Includes `exception.h` and `fpu_emu.h`.
- Depends on the exponent/sign macros and on `FPU_normalize_nuo()`.

## Integration Points
- Used by arithmetic and comparison code when denormal operands need to enter the common “valid finite” kernels.
- Serves as a glue layer between raw register images and the exp16-based arithmetic helpers.

## Risks
- The file comments note this is not exact 80486 behavior for pseudodenormals because it strips their denormal identity.
- It assumes the caller is okay with a copied-and-normalized temporary representation rather than bit-preserving emulation.

## Test/Build Signals
- No standalone tests.
- Usually exercised indirectly by denormal arithmetic/compare/load-store test cases in the emulator.
