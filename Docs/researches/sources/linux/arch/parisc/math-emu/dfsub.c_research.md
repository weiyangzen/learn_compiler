# Research: sources/linux/arch/parisc/math-emu/dfsub.c

## Purpose
- Emulates double-precision floating-point subtraction in software.
- Mirrors `dfadd.c` closely while adjusting the special-value and magnitude-path decisions for subtraction semantics.

## Important APIs/Data Structures
- `dbl_fsub(dbl_floating_point *leftptr, dbl_floating_point *rightptr, dbl_floating_point *dstptr, unsigned int *status)` is the only operation.
- Uses the same local structure as `dfadd.c`: two-word operands, `extent` for low-order alignment bits, exponent trackers, and `inexact`/`underflowtrap` booleans.
- Depends on the shared `Dbl_*` macro suite for exceptional cases, subtraction/addition of magnitudes, normalization, and final result construction.

## Control Flow
- The prologue resolves NaNs and infinities, but unlike addition it treats same-signed infinities as invalid and flips the sign of a finite divisor infinity so `x - inf` becomes `-inf`.
- It compares magnitudes, optionally swaps operands so the left side is not smaller, and in the swap case inverts the left sign because `a - b` becomes `-(b - a)` when `|b| > |a|`.
- The denormal/zero handling and normalized alignment stages are structurally the same as in `dfadd.c`, but the branch on `save` is reversed so equal-sign operands take the subtraction-of-magnitudes path.
- The subtraction path includes the same multi-stage renormalization logic, exact-zero detection, and optional underflow signaling; the other path adds magnitudes and only pre-normalizes on hidden overflow.
- Final rounding, overflow handling, and inexact signaling are identical in structure to `dfadd.c`.

## Dependencies
- Includes `float.h` and `dbl_float.h`.
- Shares its macro dependencies and old-style function style with `dfadd.c`.

## Integration Points
- This is the subtract opcode backend for the PA-RISC emulator dispatcher.
- Together with `dfadd.c`, it covers the core double add/sub arithmetic paths that `decode_exc.c` can complete after an unimplemented instruction trap.

## Risks
- The file is almost but not exactly a mirror of `dfadd.c`; subtle inversions such as the infinity-invalid condition and the `save` branch direction are easy maintenance hazards.
- Any divergence from the shared add/sub normalization and rounding strategy could make `a + (-b)` and `a - b` disagree.

## Test/Build Signals
- Build signals are the same as for `dfadd.c`: successful compilation under the permissive math-emu warning flags.
- Runtime confirmation comes from correct same-sign infinity invalid behavior, exact cancellation, and agreement with equivalent add-with-negation cases.
- Regressions would likely appear as sign mistakes around swapped magnitudes or inconsistent zero-sign selection after exact subtraction.
