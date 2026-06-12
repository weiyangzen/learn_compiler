# Research: sources/linux/arch/x86/math-emu/mul_Xsig.S

## Purpose
Implements multiplication helpers for the emulator's 12-byte `Xsig` extended-significand format.

## Important APIs/Data Structures
Exports `mul32_Xsig(Xsig *x, unsigned long mult)`, `mul64_Xsig(Xsig *x, const unsigned long long *mult)`, and `mul_Xsig_Xsig(Xsig *dest, const Xsig *mult)`. All operate on three-word fixed-point `Xsig` values in place.

## Control Flow
Each routine allocates a small stack workspace for carries, multiplies the relevant word combinations with `mull`, accumulates partial products with carry propagation, and writes the resulting three-word truncated product back to the destination operand.

## Dependencies
Depends on `fpu_emu.h`/`fpu_asm.h` for parameter and layout macros. Higher-level declarations come from `poly.h`.

## Integration Points
These helpers are used by transcendental/polynomial code that needs wider-than-64-bit intermediates. In the listed subset, `poly_2xm1.c` uses `mul_Xsig_Xsig()` directly.

## Risks
The file explicitly notes that results are neither normalized nor fully rounded and that low bits may be wrong. Callers must know those limits; treating the output as an exact high-precision product would introduce silent numeric error.

## Test/Build Signals
No direct tests are present. The clear symbol boundaries and comments about precision limits are the main integration signals for callers.
