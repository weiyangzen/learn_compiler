# Research: sources/linux/arch/mips/math-emu/dp_sqrt.c

## Purpose
- Implements software double-precision square root using an approximation table plus iterative refinement.

## Important APIs/Data Structures
- `ieee754dp_sqrt()` uses a static seed table, several temporary `union ieee754dp` values, and the shared IEEE754 CSR to control rounding during refinement.
- The function leverages `dp_div`, `dp_add`, `dp_mul`, and `dp_sub` as building blocks.

## Control Flow
- After resolving exceptional classes, the code rescales extreme exponents, builds an initial approximation, improves it through Heron-like refinement and correction steps, forces correct rounding with a chopped-division check, rescales the exponent, and restores the original CSR.

## Dependencies
- Depends on the shared IEEE754 arithmetic helpers and status register, making it one of the most interconnected double-precision math routines.

## Integration Points
- Called from `cp1emu.c` for `sqrt.d` and indirectly exercises several other math-emulation helpers during refinement.

## Risks
- This is numerically subtle code; incorrect last-bit correction or CSR restoration can produce rare but serious misrounding.

## Test/Build Signals
- Validation should emphasize exact-square cases, negative inputs, infinities/NaNs, denormals, and values near rounding boundaries.
