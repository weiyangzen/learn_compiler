# Research: sources/linux/arch/x86/math-emu/wm_sqrt.S

## Purpose
Implements the fixed-point square-root kernel for the x87 emulator using a staged Newton-method refinement strategy.

## Important APIs/Data Structures
- Exports `wm_sqrt(FPU_REG *n, unsigned int control_word)`.
- Uses several local accumulators (`FPU_accum_*`, `FPU_fsqrt_arg_*`) to hold the normalized argument, partial products, and remainder terms.

## Control Flow
- Assumes the input is a positive normalized value in `[1.0, 4.0)`, optionally halves it into `[1.0, 2.0)` for a simpler initial estimate.
- Builds a rough linear first guess, then performs several iterations of `g = (g + n/g)/2` to get to roughly 30 bits.
- Switches to correction-form refinement using `(n - g^2) / (2g)` for higher precision and then performs special near-exact checks to choose final rounding direction.
- Finishes by jumping into `fpu_reg_round` with a carefully prepared extension word.

## Dependencies
- Includes `exception.h` and `fpu_emu.h`.
- Depends on `fpu_reg_round` from `reg_round.S` and on normalized finite input supplied by higher-level square-root instruction code.

## Integration Points
- Serves as the low-level arithmetic engine for emulated x87 square-root instructions.
- Shares the same non-reentrant optional static-storage model as other old assembly kernels.

## Risks
- The algorithm is highly tuned, with threshold constants that decide whether extra precision work is needed before rounding.
- It assumes caller-side sign/tag/range validation; negative, zero, or non-normal inputs are outside this routine’s contract.
- Any change to the expected extension-bit meaning at the `fpu_reg_round` boundary can silently change final rounded roots.

## Test/Build Signals
- No standalone tests in the file.
- Indirectly validated by x87 `fsqrt` coverage, especially hard rounding cases near exact squares and range boundaries.
