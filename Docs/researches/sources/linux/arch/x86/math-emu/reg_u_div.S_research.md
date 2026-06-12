# Research: sources/linux/arch/x86/math-emu/reg_u_div.S

## Purpose
Provides the core unsigned finite division algorithm for the x87 emulator, including exponent adjustment, long-division steps, and rounding-preparation state.

## Important APIs/Data Structures
- Exports `FPU_u_div(FPU_REG *a, FPU_REG *b, FPU_REG *dest, unsigned int control_word, char *sign)`.
- Uses local accumulators `FPU_accum_*`, `FPU_result_*`, and `FPU_ovfl_flag`, either on the stack or in static storage depending on `NON_REENTRANT_FPU`.

## Control Flow
- Computes the destination exponent from the operand exponents and clamps extreme underflow early.
- Uses a fast path when the divisor has only a 32-bit high word.
- Otherwise performs multiword long division: estimate the high quotient word, subtract the product, correct if needed, then repeat for the next quotient words.
- Derives rounding information by comparing twice the remainder against the divisor, shifts for quotient overflow if necessary, and tail-jumps into `fpu_reg_round`.

## Dependencies
- Includes `exception.h`, `fpu_emu.h`, and `control_w.h`.
- Depends on `fpu_reg_round` and on the exact normalized-input contract enforced by higher-level code.

## Integration Points
- Called from `reg_divide.c` after sign/tag/special-case resolution.
- Shares its non-reentrant/static-storage option with other older `math-emu` assembly primitives.

## Risks
- This is one of the densest hand-written arithmetic routines in the emulator; borrow/carry corrections and quotient-adjustment branches are difficult to audit.
- Optional static local storage under `NON_REENTRANT_FPU` makes the routine unsafe for concurrent re-entry.
- Assumes the divisor is normalized and non-zero; callers must enforce that invariant.

## Test/Build Signals
- No standalone tests.
- Indirectly validated by floating-point divide instruction coverage, especially quotient rounding and underflow/overflow corner cases.
