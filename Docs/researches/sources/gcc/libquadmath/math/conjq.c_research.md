# Research: sources/gcc/libquadmath/math/conjq.c

## Purpose
Implements the quad-precision complex conjugation primitive `conjq`.

## Important APIs/Data Structures
- Public API: `__complex128 conjq(__complex128 z)`.
- Uses compiler complex conjugation operator `~z`.

## Control Flow
There is no branching or manual component access. The function returns the compiler-generated conjugate of the input complex value.

## Dependencies
Depends on `quadmath-imp.h` for `__complex128` support and on the compiler’s complex operator semantics.

## Integration Points
This is a standard C99 complex helper that complements `crealq`, `cimagq`, and `cprojq`. Other code can depend on it without pulling in larger numerical kernels.

## Risks
Implementation risk is minimal; the only material dependency is correct compiler support for complex conjugation on the quad complex type.

## Test/Build Signals
No local tests. Successful compilation is the main signal that the operator and type are supported in the target toolchain.
