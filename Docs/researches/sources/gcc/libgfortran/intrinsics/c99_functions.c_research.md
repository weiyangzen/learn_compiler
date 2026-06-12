# Research: sources/gcc/libgfortran/intrinsics/c99_functions.c

## Purpose
This file is a portability layer for missing C99 math and complex functions. It fills libc gaps so libgfortran can expose a consistent intrinsic surface across older or partial C libraries.

## Important APIs/Data Structures
The file defines a very large set of fallback wrappers such as `j0f`, `erfcf`, `round`, `roundf`, `log10l`, `nextafterf`, `cabs*`, `cexp*`, `clog*`, `cpow*`, `csqrt*`, and many trigonometric or hyperbolic complex functions. It uses helper macros `REALPART`, `IMAGPART`, and `COMPLEX_ASSIGN` to manipulate C complex values portably.

## Control Flow
Most of the file is conditional compilation. When `config.h` says a function is missing but a broader-precision primitive exists, the fallback wrapper forwards through conversion. For functions absent even at wider precision, the file provides algorithmic implementations, notably for `nextafterf`, rounding families, `log10l`, and several complex transcendental functions built from identities such as `exp(a+ib)=exp(a)(cos b + i sin b)` and `pow(base,power)=cexp(power*clog(base))`.

## Dependencies
It depends on `config.h`, `libgfortran.h`, target libc math entry points, compiler builtins for some inline fallbacks, and C complex support conventions.

## Integration Points
This file underpins many Fortran intrinsic implementations indirectly. Other runtime code can assume these C99-ish math symbols exist after libgfortran builds, regardless of host libc completeness.

## Risks
This is one of the highest portability-risk files in the set because it encodes many numerical identities, precision conversions, and feature-macro combinations. Behavior can vary at the edges for NaNs, infinities, subnormals, branch cuts, and long-double formats. The file also accumulates technical debt because every new libc/toolchain combination can expose a different missing-function matrix.

## Test/Build Signals
Build signals are the dense `HAVE_*` macro matrix from `config.h`. Numerical regression tests are essential here, especially for long-double fallbacks, complex branch cuts, and functions implemented algorithmically rather than by direct libc delegation.
