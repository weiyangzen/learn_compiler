# Research: sources/linux/arch/x86/math-emu/reg_mul.c

## Purpose
Implements the high-level multiply semantics for the x87 emulator and delegates the finite fast path to the unsigned multiplication kernel.

## Important APIs/Data Structures
- Exports `FPU_mul(FPU_REG const *b, u_char tagb, int deststnr, int control_w)`.
- Uses `FPU_REG` stack destinations and x87 tag/sign metadata.

## Control Flow
- For two valid finite operands, computes the result sign and calls `FPU_u_mul()` with the summed exponents.
- If either operand is denormal, raises the denormal exception path, converts through `FPU_to_exp16()`, and retries with exp16 exponents.
- Handles zero results, NaN propagation, invalid `0 * infinity`, and infinity propagation according to x87 rules.
- Restores the saved destination sign if the low-level kernel reports an error.

## Dependencies
- Includes `fpu_emu.h`, `exception.h`, `reg_constant.h`, and `fpu_system.h`.
- Depends on `FPU_u_mul()`, `FPU_to_exp16()`, `FPU_Special()`, `real_2op_NaN()`, and standard tag/exception helpers.

## Integration Points
- Works as the instruction-semantics wrapper over `reg_u_mul.S`.
- Updates the x87 destination register and tag state directly in the stack image.

## Risks
- Correct behavior depends on distinguishing “special tag” from `FPU_Special()` subtype correctly before applying arithmetic rules.
- Zero, denormal, and infinity combinations are semantically dense and easy to regress if reordered.
- The NaN path uses `&st(0)` as context for `real_2op_NaN()`, so caller expectations about destination/source identity matter.

## Test/Build Signals
- No file-local tests.
- Runtime validation comes from x87 multiply instruction coverage and successful integration with `reg_u_mul.S`.
