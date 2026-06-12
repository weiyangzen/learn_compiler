# Research: sources/linux/arch/mips/math-emu/sp_fdp.c

## Purpose
This file converts an emulated double-precision operand into a single-precision result.

## Important APIs/Data Structures
The exported routine is `ieee754sp_fdp()`, assisted by the local NaN payload converter `ieee754sp_nan_fdp()`. It uses both DP and SP explosion macros and ultimately repacks through `ieee754sp_format()`.

## Control Flow
The helper classifies the double-precision input, propagates or quiets NaNs, passes infinities and zeros through directly, explicitly underflows all DP denormals because they cannot be represented as normal SP values, then sticky-shifts the DP mantissa down from 52 fraction bits to the SP formatter's `23+3` work width before calling `ieee754sp_format()`.

## Dependencies
It depends on both precision-specific internal headers and the shared CSR rounding/exception semantics. Visible compile-time dependencies include `"ieee754sp.h"`, `"ieee754dp.h"`.

## Integration Points
This conversion path backs emulated `cvt.s.d` style instructions and any internal helper that narrows a DP intermediate to SP.

## Risks
The critical cases are NaN payload narrowing, legacy-vs-2008 NaN mode, and the fact that every DP denormal becomes an SP underflow path rather than a preserved finite value. Mishandling the sticky shift would produce silent rounding errors near the SP precision boundary.

## Test/Build Signals
Build confidence is successful linkage against both the SP and DP helper layers. Runtime confidence comes from correct results and exception flags for NaNs, infinities, DP denormals, and large finite values near SP precision limits.
