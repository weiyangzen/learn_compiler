# Research: sources/linux/arch/x86/math-emu/round_Xsig.S

## Purpose
Provides normalization helpers for 96-bit `Xsig` intermediates and a simple rounding routine used by transcendental approximation code before converting back to `FPU_REG`.

## Important APIs/Data Structures
- Exports `round_Xsig(Xsig *n)` and `norm_Xsig(Xsig *n)`.
- Operates on the three 32-bit words of `Xsig`.

## Control Flow
- Both routines normalize by left-shifting until the top bit of the most significant word is set, recording the net shift count as the return value.
- `round_Xsig()` then looks at the top bit of the low word to decide whether to increment the middle/upper words and handles carry into a renormalized `1.0` form.
- `norm_Xsig()` stops after normalization and returns the shift count without rounding.

## Dependencies
- Includes `fpu_emu.h` for `Xsig` layout and parameter macros.

## Integration Points
- Used by `poly_atan.c`, `poly_l2.c`, `poly_sin.c`, and `poly_tan.c` to finish fixed-point polynomial results.

## Risks
- Rounding uses only the low-word top bit rather than full sticky-state tracking, so callers must structure intermediates to fit that contract.
- `norm_Xsig()` intentionally limits how far it normalizes after repeated 32-bit shifts; callers need to understand the returned exponent adjustment.

## Test/Build Signals
- No direct tests.
- Behavior is indirectly validated through the transcendental instruction paths that consume `Xsig` results.
