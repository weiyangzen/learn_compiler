# Research: sources/linux/include/vdso/bits.h

## Purpose
This header provides lightweight bit construction macros for generic vDSO code.

## Important APIs/Data Structures
It defines `BIT(nr)` and `BIT_ULL(nr)` using `UL(1)` and `ULL(1)` from vDSO constant helpers.

## Control Flow
There is no runtime control flow beyond macro expansion into shift expressions.

## Dependencies
It includes `<vdso/const.h>` for `UL()` and `ULL()` literal construction.

## Integration Points
It is used by vDSO data headers to build clock masks such as high-resolution, coarse, raw, and auxiliary clock sets.

## Risks
Shifts must remain within the width of the chosen type. These macros intentionally mirror kernel bit helpers but are scoped for vDSO-safe includes.

## Test/Build Signals
Build signals include successful vDSO compilation and correct mask constants in `vdso/datapage.h`.
