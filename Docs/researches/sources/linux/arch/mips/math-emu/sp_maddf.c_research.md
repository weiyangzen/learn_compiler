# Research: sources/linux/arch/mips/math-emu/sp_maddf.c

## Purpose
This file implements fused single-precision multiply-add and its sign-variant family for the software FP emulator.

## Important APIs/Data Structures
The core engine is `_sp_maddf()`, parameterized by `enum maddf_flags`, with public wrappers `ieee754sp_maddf()`, `ieee754sp_msubf()`, `ieee754sp_madd()`, `ieee754sp_msub()`, `ieee754sp_nmadd()`, and `ieee754sp_nmsub()`. The code uses 64-bit temporaries to keep product and addend aligned at higher precision before final SP rounding.

## Control Flow
The helper explodes `z`, `x`, and `y`, applies flag-controlled sign inversion to the product and/or addition term, gives signaling NaNs highest precedence, handles infinity/zero corner cases before any real arithmetic, multiplies normalized mantissas into a 64-bit intermediate, aligns the product and addend exponents, then performs the fused add/subtract before one final `ieee754sp_format()` call.

## Dependencies
It depends on the shared single-precision arithmetic infrastructure plus the internal `maddf_flags` enum from `ieee754int.h`. Visible compile-time dependencies include `"ieee754sp.h"`.

## Integration Points
This is the software implementation path for the MIPS fused multiply-add instruction family, so it integrates with CP1 decode as a single-rounding operation rather than a compose-two-helpers sequence.

## Risks
The risk is that fused operations are more semantically constrained than separate multiply then add. Wrong NaN precedence, mishandled infinity combinations, or accidental double-rounding would make the emulation observably different from hardware FMA behavior.

## Test/Build Signals
Build signals are successful linkage of the wrapper family against `_sp_maddf()` and the IEEE754 common helpers. Runtime signals are correct one-rounding results and exception flags for FMA edge cases, especially `0 * inf`, opposing infinities, and cancellation after a large product.
