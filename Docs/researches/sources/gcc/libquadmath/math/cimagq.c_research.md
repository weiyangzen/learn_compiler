# Research: sources/gcc/libquadmath/math/cimagq.c

## Purpose
Provides the quad-precision complex imaginary-part accessor `cimagq`.

## Important APIs/Data Structures
- Public API: `__float128 cimagq(__complex128 z)`.
- Uses the compiler-provided `__imag__` complex component extractor.

## Control Flow
There is no branching. The function simply returns the imaginary component of the incoming `__complex128` value.

## Dependencies
Depends on `quadmath-imp.h` for the quad complex type definitions and ABI compatibility.

## Integration Points
This is a standard C99 complex accessor exported by `libquadmath`. It complements `crealq`, `conjq`, and the helper macros used in `complex.c`.

## Risks
The implementation is trivial; the only real risk is ABI/layout mismatch for `__complex128` if compiler support changes.

## Test/Build Signals
No tests are embedded. Build success mostly signals that the compiler and headers agree on `__complex128` support.
