# Research: sources/linux/arch/mips/math-emu/ieee754int.h

## Purpose
This header provides the shared internal macro layer that bridges the public IEEE754 interface and the precision-specific SP/DP implementation files.

## Important APIs/Data Structures
Important definitions include `CLPAIR`, `enum maddf_flags`, the exception helpers `ieee754_clearcx()`, `ieee754_setcx()`, `ieee754_setandtestcx()`, `ieee754_class_nan()`, and the large `EXPLODE*` / `FLUSH*` macro families that unpack or denormal-flush operands in place.

## Control Flow
There is no standalone runtime control flow; instead the arithmetic files inline these macros to classify operands, convert denormals into normalized temporary representations, or flush them to zero when `ieee754_csr.nod` is set.

## Dependencies
It depends on `ieee754.h` for the public class values, CSR layout, and visible union definitions that the macros unpack. Visible compile-time dependencies include `"ieee754.h"`.

## Integration Points
This header is included by both `ieee754sp.h` and `ieee754dp.h`, so it is effectively the shared implementation vocabulary for every arithmetic, conversion, comparison, and fused-operation helper in the directory.

## Risks
The risk is macro opacity: most logic is expanded at call sites, which makes debugging and auditing difficult. Any change to the explode/flush macros affects dozens of helpers simultaneously and can subtly alter NaN classification or denormal behavior.

## Test/Build Signals
Build confidence is that all precision-specific math files compile after macro expansion. Runtime confidence comes from consistent exception behavior and identical class/flush semantics across SP and DP operations.
