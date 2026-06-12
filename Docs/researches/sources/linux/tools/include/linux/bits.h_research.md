# Research: sources/linux/tools/include/linux/bits.h

## Purpose
Defines typed bit and mask construction macros used throughout tools headers.

## Important APIs/data structures
`BIT_MASK`, `BIT_WORD`, `BIT_ULL_MASK`, `BIT_ULL_WORD`, `BITS_PER_BYTE`, `BITS_PER_TYPE`, `GENMASK`, `GENMASK_ULL`, typed `GENMASK_U*`, and typed `BIT_U*`.

## Control flow
For C compilation the macros use compile-time checks to reject inverted ranges or out-of-range bit numbers, then construct masks using max/min values and shifts. Assembly gets simpler UAPI mask forms.

## Dependencies
Includes `vdso/bits.h`, `uapi/linux/bits.h`, and for C builds `linux/build_bug.h`, `linux/compiler.h`, and `linux/overflow.h`.

## Integration points
Feeds bitops, GFP flag definitions, CoreSight masks, and generic field construction.

## Risks
Invalid constants intentionally trigger build errors. Dynamic values bypass some compile-time checks and require caller discipline.

## Test/build signals
Compile tests around boundary bits, full-width masks, invalid ranges, and typed 8/16/32/64-bit masks.
