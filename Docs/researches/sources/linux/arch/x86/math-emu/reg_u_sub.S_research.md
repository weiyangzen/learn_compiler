# Research: sources/linux/arch/x86/math-emu/reg_u_sub.S

## Purpose
Implements the low-level unsigned subtraction kernel for normalized finite operands where the caller already knows `arg1 >= arg2`.

## Important APIs/Data Structures
- Exports `FPU_u_sub(FPU_REG *arg1, FPU_REG *arg2, FPU_REG *answ, int control_w, ...)`.
- Works on aligned `FPU_REG` significands plus an extension word for sticky bits.

## Control Flow
- Copies the smaller operand into a temporary register, right-shifts it according to exponent difference, and preserves a sticky indication in the extension word.
- Subtracts the aligned operand from the larger significand.
- Detects exact zero, otherwise renormalizes the result by shifting left and decrementing the exponent.
- Tail-jumps into `fpu_reg_round` to apply the architectural precision/rounding rules.

## Dependencies
- Includes `exception.h`, `fpu_emu.h`, and `control_w.h`.
- Depends on `fpu_reg_round`.

## Integration Points
- Used by `FPU_add()` and `FPU_sub()` after high-level sign/magnitude comparison decides subtraction is the right primitive.

## Risks
- The rare shift-by-65 and “almost zero but not zero” cases are especially subtle and only partially guarded by `PARANOID` checks.
- Borrow-free subtraction is assumed by design; violating the caller’s `arg1 >= arg2` precondition corrupts results.

## Test/Build Signals
- No direct tests.
- Indirectly covered by finite subtraction and cancellation test cases across x87 arithmetic instructions.
