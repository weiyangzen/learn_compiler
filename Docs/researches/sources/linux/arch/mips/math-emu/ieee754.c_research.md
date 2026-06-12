# Research: sources/linux/arch/mips/math-emu/ieee754.c

## Purpose
This file centralizes the canonical single- and double-precision special-value tables used by the MIPS software IEEE754 implementation.

## Important APIs/Data Structures
The exported data structures are `__ieee754dp_spcvals[]` and `__ieee754sp_spcvals[]`, which back public macros such as `ieee754sp_zero()`, `ieee754sp_inf()`, `ieee754dp_indef()`, and the min/max normal and denormal constructors declared in `ieee754.h`.

## Control Flow
There is no runtime control flow beyond static initialization. The file uses initializer macros to encode sign, biased exponent, and mantissa for a fixed set of constants including zeroes, ones, tens, infinities, legacy and 2008 indefinite quiet NaNs, extrema, and a couple of large powers of ten.

## Dependencies
It depends on the single- and double-precision layout macros from `ieee754sp.h` and `ieee754dp.h`, which define the exponent bias and field widths used in the initializers. Visible compile-time dependencies include `<linux/compiler.h>`, `"ieee754.h"`, `"ieee754sp.h"`, `"ieee754dp.h"`.

## Integration Points
Every math-emu arithmetic file pulls special values from these arrays through macros rather than rebuilding bit patterns locally, so this file is a shared contract for exceptional results across the entire emulator.

## Risks
Because the arrays are indexed indirectly through macros, a single wrong initializer would propagate everywhere: overflow returns, indefinite results, fast-path integer conversions, and comparisons. The legacy-vs-2008 NaN slots are particularly sensitive because higher-level code indexes them conditionally via `ieee754_csr.nan2008`.

## Test/Build Signals
Build confidence is mostly link-time: the arrays must resolve for all special-value macros used elsewhere. Runtime confidence comes from every path that returns zero, infinity, indefinite NaN, min/max normal, or min denormal through those macros.
