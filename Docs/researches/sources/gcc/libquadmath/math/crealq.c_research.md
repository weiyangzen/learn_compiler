# Research: sources/gcc/libquadmath/math/crealq.c

## Purpose
Provides the quad-precision complex real-part accessor `crealq`.

## Important APIs/Data Structures
- Public API: `__float128 crealq(__complex128 z)`.
- Uses the compiler-provided `__real__` extractor.

## Control Flow
There is no branching. The function returns the real component of the input complex value directly.

## Dependencies
Depends on `quadmath-imp.h` and compiler support for `__complex128` component extraction.

## Integration Points
This is one of the basic C99 complex support routines exported by `libquadmath`, paired with `cimagq` and `conjq`.

## Risks
Minimal implementation risk; any issue would come from ABI/compiler mismatches rather than logic in the file.

## Test/Build Signals
No embedded tests. Successful compilation is the primary build signal.
