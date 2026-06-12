# Research: sources/gcc/libstdc++-v3/include/tr1/math.h

## Purpose
This TR1 header publishes math and special-function names into the expected header namespace by including `tr1/cmath` and then selectively re-exporting TR1 functions with `using` declarations.

## Important APIs/data structures
- Conditional block under `_GLIBCXX_USE_C99_MATH_TR1` re-exports standard C99-style functions such as `acos`, `atan2`, `pow`, `round`, `tgamma`, and `trunc`.
- Unconditional `using std::tr1::...` declarations expose TR1 special functions such as `assoc_laguerre`, `beta`, `comp_ellint_*`, `cyl_bessel_*`, `expint`, `hermite`, `hyperg`, `riemann_zeta`, and spherical Bessel/Legendre/Neumann families.

## Control flow
- No runtime control flow exists.
- Compile-time feature macros determine whether the C99 math function set is re-exported.
- Special-function names are always forwarded from `std::tr1` in this header.

## Dependencies
- `bits/requires_hosted.h`
- `tr1/cmath`
- Feature macro `_GLIBCXX_USE_C99_MATH_TR1`

## Integration points
- Provides the TR1 `<math.h>` spelling while preserving implementation in `tr1/cmath`.
- Bridges older header naming conventions to the TR1 namespace where the actual functions live.

## Risks
- Symbol availability changes with `_GLIBCXX_USE_C99_MATH_TR1`, so consumers can see configuration-dependent API sets.
- Any semantic or ABI issue comes from `tr1/cmath` and the underlying special-function implementations, not from this forwarding header.

## Test/build signals
- The dense `using` list is a build-time signal that symbol exposure must remain synchronized with `tr1/cmath`.
- Successful compilation mainly verifies feature-macro configuration and presence of the referenced TR1 functions.
