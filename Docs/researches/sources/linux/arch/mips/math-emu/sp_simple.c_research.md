# Research: sources/linux/arch/mips/math-emu/sp_simple.c

## Purpose
This file implements the simple single-precision unary operations `ABS.S` and `NEG.S`.

## Important APIs/Data Structures
The exported entry points are `ieee754sp_abs()` and `ieee754sp_neg()`. They either manipulate the sign bit directly when `ieee754_csr.abs2008` is enabled or fall back to `ieee754sp_add()` / `ieee754sp_sub()` with a temporary rounding-mode override.

## Control Flow
In IEEE754-2008 mode the helpers are straightforward bit edits: negate toggles the sign bit and abs clears it. In legacy mode they emulate the operation via arithmetic against zero while temporarily forcing round-toward-minus-infinity, so the legacy NaN and exception behavior comes from the regular arithmetic paths.

## Dependencies
It depends on the per-thread emulated CSR because `abs2008` and the temporary rounding-mode override both live in that shared state. Visible compile-time dependencies include `"ieee754sp.h"`.

## Integration Points
These helpers back emulated unary FP instructions and intentionally reuse the full arithmetic engine when the architecture mode requires legacy behavior rather than simple sign-bit twiddling.

## Risks
The biggest risk is mode-dependent behavior. The direct-bit and arithmetic-emulation paths can diverge on NaNs, exceptions, and signed zero semantics if the architectural interpretation of `abs2008` is not mirrored precisely.

## Test/Build Signals
Build confidence is successful compilation and linkage against the SP add/sub helpers. Runtime confidence comes from correct results and exception behavior for zeroes, NaNs, and legacy-vs-2008 mode switches.
