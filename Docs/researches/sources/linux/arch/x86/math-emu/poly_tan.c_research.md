# Research: sources/linux/arch/x86/math-emu/poly_tan.c

## Purpose
Implements the tangent approximation for the x87 emulator on a range-reduced positive operand, including the reciprocal transform needed near `pi/2`.

## Important APIs/Data Structures
- Exports `poly_tan(FPU_REG *st0_ptr)`.
- Uses four coefficient tables for odd/even and positive/negative polynomial contributions plus the `twothirds` constant.
- Uses `Xsig` fixed-point accumulators and `FPU_shrx()` for argument alignment.

## Control Flow
- Assumes a non-negative reduced argument and splits at approximately `pi/4`.
- For arguments above that threshold, it replaces `x` with `pi/2 - x`, normalizes the transformed value, and remembers that the final result must be inverted.
- Builds `arg^2` and `arg^4`, evaluates a rational approximation for the tangent correction term, then adds the linear `arg` contribution.
- In the inverted case it applies an extra fix-up for `pi/2` truncation error and computes `1/tan(pi/2-x)` to recover `tan(x)`.
- Rounds the result back into `st(0)` as a positive valid number.

## Dependencies
- Includes `exception.h`, `reg_constant.h`, `fpu_emu.h`, `fpu_system.h`, `control_w.h`, and `poly.h`.
- Depends on `polynomial_Xsig()`, `div_Xsig()`, `mul64_Xsig()`, `mul_Xsig_Xsig()`, `round_Xsig()`, and `FPU_shrx()`.

## Integration Points
- Meant to be called after argument reduction has confined the operand to the principal range and normalized sign handling.
- Updates the in-place `st(0)` register image and its tag.

## Risks
- The routine hard-assumes a positive operand outside `PARANOID` builds, so callers must enforce sign/range discipline.
- There is a narrow special case for a rounded `pi/2` subtraction result of all ones, which shows how sensitive the code is near asymptotes.
- Reciprocal recovery near `pi/2` amplifies approximation and `pi/2`-constant error.

## Test/Build Signals
- No direct tests in-file.
- Behavior is indirectly checked by x87 tangent instruction coverage and `PARANOID` assertions in debug-style builds.
