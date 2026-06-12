# Research: sources/gcc/libquadmath/math/cprojq.c

## Purpose
Implements projection of a quad complex number onto the Riemann sphere via `cprojq`.

## Important APIs/Data Structures
- Public API: `__complex128 cprojq(__complex128 x)`.
- Helpers: `isinfq`, `copysignq`.

## Control Flow
The function checks whether either the real or imaginary component is infinite. If so, it returns positive infinity on the real axis and a signed zero imaginary component preserving the sign of the input imaginary part; otherwise it returns the input unchanged.

## Dependencies
Depends on `quadmath-imp.h` and basic quad predicates/sign helpers.

## Integration Points
This is a standards-facing complex helper that complements `crealq`, `cimagq`, and `conjq`. It is independent of the larger transcendental kernels.

## Risks
Low algorithmic risk; the main requirement is preserving the correct signed-zero convention when projecting infinities.

## Test/Build Signals
No local tests. Build success indicates the quad complex ABI and infinity predicates are available.
