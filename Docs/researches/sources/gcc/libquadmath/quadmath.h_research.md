# Research: sources/gcc/libquadmath/quadmath.h

## Purpose
Public API header for libquadmath, declaring quad-precision real/complex math functions, conversion APIs, constants, and type definitions.

## Important APIs/data structures
- Defines `__complex128` in an architecture-sensitive way.
- Declares the public real, complex, and conversion interfaces, including:
  - math functions such as `acosq`, `sqrtq`, `powq`,
  - complex functions such as `cexpq`, `csqrtq`,
  - `strtoflt128`,
  - `quadmath_snprintf`.
- Publishes `FLT128_*` constants, `HUGE_VALQ`, and `M_*q` mathematical constants.
- Inline accessors:
  - `cimagq`
  - `crealq`
  - `conjq`

## Control flow
- Mostly declarative; only the inline complex helpers execute code, directly projecting real/imaginary parts or conjugation from the compiler’s complex representation.

## Dependencies
- `stdlib.h`
- C++ compatibility macros for `throw()` vs `__nothrow__`
- Compiler support for `__float128` and complex modes

## Integration points
- Included by public callers and by internal headers such as `quadmath-imp.h` and `quadmath_weak.h`.
- Defines the signatures matched by the printf and strtod implementations in this work item.

## Risks
- ABI sensitivity around `__complex128` mode selection on PowerPC vs other targets.
- Public constants and prototypes must stay synchronized with actual library implementations; drift here becomes user-visible immediately.

## Test/build signals
- Successful public compilation of client code using `__float128`, `__complex128`, and `quadmath_snprintf` is the primary signal.
- ABI compatibility tests matter more here than unit tests because this header defines the external contract.
