# Research: sources/linux/arch/x86/math-emu/reg_divide.c

## Purpose
Implements the high-level divide instruction semantics for the x87 emulator, including operand selection, sign computation, zero/infinity rules, NaN propagation, and denormal handling.

## Important APIs/Data Structures
- Exports `FPU_div(int flags, int rm, int control_w)`.
- Uses local temporaries `x` and `y` to hold positive-magnitude copies for the unsigned division kernel.
- Relies on x87 decode flags such as `DEST_RM`, `REV`, and `LOADED`.

## Control Flow
- Decodes source and destination operands according to the x87 instruction form.
- Computes the result sign as `signa ^ signb`.
- Fast path for two valid finite operands copies both values, clears their signs, and calls `FPU_u_div()`.
- Non-fast paths normalize `TAG_Special`, convert denormals through `FPU_to_exp16()`, produce zero results for finite-over-infinity or zero numerators, and raise invalid/divide-by-zero for `0/0` or finite/zero.
- NaNs are handed to `real_2op_NaN()` with operand ordering chosen to preserve instruction semantics.

## Dependencies
- Includes `exception.h`, `reg_constant.h`, `fpu_emu.h`, and `fpu_system.h`.
- Depends on `FPU_u_div()`, `FPU_to_exp16()`, `FPU_Special()`, `denormal_operand()`, `FPU_divide_by_zero()`, and NaN helpers.

## Integration Points
- This is the semantic wrapper around the assembly division kernel in `reg_u_div.S`.
- Updates x87 stack tags and destination registers in-place based on the decoded instruction shape.

## Risks
- Instruction decode flags materially change operand order, destination slot, and NaN precedence; mistakes here produce instruction-specific regressions.
- The code has many narrow special-value branches, so refactoring can easily break IEEE/x87 corner cases.
- Denormal behavior mixes hardware exception rules with the emulator’s exp16 conversion model.

## Test/Build Signals
- No in-file tests.
- Coverage comes from divide instruction tests, special-value regression tests, and successful linkage against `reg_u_div.S`.
