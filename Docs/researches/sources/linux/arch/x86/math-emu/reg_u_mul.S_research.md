# Research: sources/linux/arch/x86/math-emu/reg_u_mul.S

## Purpose
Implements the core unsigned finite multiply kernel for the x87 emulator.

## Important APIs/Data Structures
- Exports `FPU_u_mul(FPU_REG *a, FPU_REG *b, FPU_REG *c, unsigned int cw)`.
- Uses local partial-product storage `FPU_accum_0` and `FPU_accum_1`.

## Control Flow
- Multiplies the low and high 32-bit halves of the two significands and accumulates the cross terms into an approximate 128-bit product.
- Computes the destination exponent from the caller-supplied exponent sum minus bias and clamps very small values to `EXP_WAY_UNDER`.
- Normalizes the top bit of the product, synthesizes a sticky extension bit from discarded lower words, and then tail-jumps into `fpu_reg_round`.

## Dependencies
- Includes `exception.h`, `fpu_emu.h`, and `control_w.h`.
- Depends on `fpu_reg_round` for final architecture-visible rounding and exceptions.

## Integration Points
- Called by `reg_mul.c` after all tag and sign decisions are resolved.

## Risks
- Product assembly is manual and tightly coupled to operand normalization assumptions.
- The “sticky extension” encoding must stay compatible with `reg_round.S`; any contract drift breaks rounded results.
- Like other assembly kernels here, the optional static-storage mode is not reentrant.

## Test/Build Signals
- No file-local tests.
- Exercised by x87 multiply instruction coverage and by general rounding-mode regression tests.
