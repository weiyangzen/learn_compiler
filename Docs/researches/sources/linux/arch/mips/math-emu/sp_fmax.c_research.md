# Research: sources/linux/arch/mips/math-emu/sp_fmax.c

## Purpose
This file implements IEEE754-2008 single-precision `fmax` selection plus its absolute-magnitude variant `fmaxa`.

## Important APIs/Data Structures
The exported entry points are `ieee754sp_fmax` and `ieee754sp_fmaxa`. Both use operand explosion/classification macros, special-value constructors such as `ieee754sp_zero()` or `ieee754sp_inf()`, and the shared signaling-NaN helper `ieee754sp_nanxcpt()`.

## Control Flow
Each function first clears exceptions, classifies both operands, gives signaling NaNs precedence, prefers numeric operands over quiet NaNs, then applies `fmax`-specific ordering rules for infinities, signed zeros, exponents, and mantissas. `fmaxa` switches the final comparison to absolute magnitude after the shared special-case handling. The ordinary form uses signed ordering, while the `a` form switches to absolute-magnitude selection after the shared NaN/infinity/zero handling.

## Dependencies
The implementation depends on the internal single-precision classification macros and the shared CSR exception machinery declared by the IEEE754 headers. Visible compile-time dependencies include `"ieee754sp.h"`.

## Integration Points
These routines back MIPS R6-style `MIN`, `MAX`, `MINA`, and `MAXA` instructions in the software FP emulator and share the same CSR exception accounting as the rest of the arithmetic library.

## Risks
The main risk is semantic drift from IEEE754-2008 edge cases: quiet-NaN preference, signed-zero tie-breaking, and choosing between ordinary ordering and absolute-magnitude ordering. Those cases are exactly where hardware/software mismatches are hardest to detect by inspection.

## Test/Build Signals
Successful build and linkage into the MIPS math emulator are the first signals. Runtime confidence comes from directed tests that cover NaNs, +/-0, +/-inf, equal magnitudes with opposite signs, and the absolute-magnitude variants.
