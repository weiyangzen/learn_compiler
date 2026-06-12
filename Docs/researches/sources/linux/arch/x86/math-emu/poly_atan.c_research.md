# Research: sources/linux/arch/x86/math-emu/poly_atan.c

## Purpose
Implements `poly_atan()`, the math-emulator fixed-point approximation for `atan(st(1)/st(0))`, including quadrant correction so the final result matches x87 `fpatan` behavior rather than a simple first-quadrant arctangent.

## Important APIs/Data Structures
- `poly_atan(FPU_REG *st0_ptr, u_char st0_tag, FPU_REG *st1_ptr, u_char st1_tag)` is the only exported routine in this file.
- Uses `Xsig` as the 96-bit fixed-point working type and local coefficient tables (`oddnegterms`, `oddplterms`, `fixedpterm`, `pi_signif`).
- Relies on helpers from `poly.h` and the emulator core: `div_Xsig()`, `mul_Xsig_Xsig()`, `polynomial_Xsig()`, `norm_Xsig()`, `round_Xsig()`, `FPU_round()`, `FPU_settagi()`, and status flag helpers.

## Control Flow
- Computes the relative magnitude of `st0` and `st1`; if `|st0| < |st1|` it inverts the ratio so the polynomial sees a small argument and remembers that a `pi/2 - x` correction is needed.
- Converts arguments above `sqrt(2)-1` with the standard `atan` identity so the polynomial is evaluated on a narrower interval.
- Builds `arg^2` and `arg^4`, evaluates the odd numerator/denominator polynomial in fixed point, and reconstructs the approximation.
- Applies deferred angle corrections in sequence: transformed (`pi/4 - x`), inverted (`pi/2 - x`), and sign/quadrant (`pi - x` for negative `st0`).
- Rounds the 96-bit accumulator back into `st(1)`, updates the tag, and sets a default precision flag direction.

## Dependencies
- Includes `exception.h`, `reg_constant.h`, `fpu_emu.h`, `fpu_system.h`, `status_w.h`, `control_w.h`, and `poly.h`.
- Depends on the fixed-point helpers implemented elsewhere in the math emulator, especially `polynomial_Xsig()` and `round_Xsig()`.

## Integration Points
- Serves as a transcendental backend for the x87 emulator rather than a standalone math routine.
- Writes the rounded result into `st(1)` and updates x87 tag/status state through `FPU_settagi()` and precision-flag helpers.

## Risks
- Correctness depends on several range transforms and hard-coded constants; an error in any threshold or `pi` fragment changes quadrant handling, not just local approximation error.
- The denormal path uses `FPU_to_exp16()` in-place on the incoming registers, which the comment already notes can produce stack contents that are not strictly hardware-compatible.
- Precision-flag direction is guessed rather than derived from the exact residual.

## Test/Build Signals
- No file-local tests or assertions beyond `PARANOID` internal checks.
- Built as part of the x86 math emulator; behavior is indirectly validated by x87 transcendental instruction tests and overall `math-emu` build success.
