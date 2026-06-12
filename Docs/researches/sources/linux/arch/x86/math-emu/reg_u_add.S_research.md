# Research: sources/linux/arch/x86/math-emu/reg_u_add.S

## Purpose
Implements the low-level unsigned finite addition kernel used when two normalized operands have the same sign.

## Important APIs/Data Structures
- Exports `FPU_u_add(FPU_REG *arg1, FPU_REG *arg2, FPU_REG *answ, int control_w, ...)`.
- Operates directly on `FPU_REG` field offsets and tail-jumps to `fpu_reg_round`.

## Control Flow
- Picks the operand with the larger exponent as the unshifted base and right-shifts the smaller operand into an extended 96-bit temporary with sticky-bit tracking.
- Adds aligned significands and extension.
- If the addition overflows the explicit top bit, shifts the result right one and increments the exponent.
- Jumps into `fpu_reg_round` to perform precision selection, rounding, and final exception handling.

## Dependencies
- Includes `exception.h`, `fpu_emu.h`, and `control_w.h`.
- Depends on `fpu_reg_round` from `reg_round.S`.

## Integration Points
- Called by `FPU_add()` after high-level sign and tag resolution decides that an unsigned same-sign add is the correct primitive.

## Risks
- Correct sticky-bit formation during large right shifts is essential for later rounding accuracy.
- The kernel assumes both inputs are normalized finite values; it does not protect itself from arbitrary tags outside `PARANOID` builds.

## Test/Build Signals
- No direct tests.
- Validated transitively by finite x87 addition tests and any rounding-mode regressions that reach `FPU_add()`.
