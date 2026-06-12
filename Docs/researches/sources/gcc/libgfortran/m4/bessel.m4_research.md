# Research: sources/gcc/libgfortran/m4/bessel.m4

## Purpose
`bessel.m4` generates transformational intrinsic implementations for `BESSEL_JN` and `BESSEL_YN`. It wraps platform math-library primitives and extends them to array-valued order ranges using recurrence relations.

## Important APIs/data structures
- Includes `iparm.m4` and `mtype.m4`, then uses `mathfunc_macro`/`hasmathfunc(...)` to select backend math functions.
- Generates `bessel_jn_r<kind>` and `bessel_yn_r<kind>` routines returning results in rank-1 array descriptors.
- Uses descriptor helpers such as `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_EXTENT`, and `xmallocarray`.

## Control flow
- Each generated routine allocates the return array if needed and optionally bounds-checks its extent.
- For `BESSEL_JN`, the code seeds the highest requested orders using `jn` and then iterates backward with the standard recurrence.
- For `BESSEL_YN`, the code seeds the lowest orders using `yn` and iterates forward.
- Special cases handle `n2 < n1`, singleton ranges, and `x == 0`.

## Dependencies
- Depends on configured math-function availability through `mtype.m4`.
- Uses `compile_options.bounds_check`, runtime error helpers, descriptor macros, and allocation helpers from `libgfortran.h`.

## Integration points
- The generated functions become the runtime implementation for Fortran transformational Bessel intrinsics over order intervals.
- Kind-specific float support ties directly into real-kind configuration and math backend availability.

## Risks
- Numerical stability depends on recurrence direction and backend `jn`/`yn` quality; extreme argument/order combinations may be sensitive.
- Array allocation and extent validation are embedded in the runtime implementation, so descriptor mistakes surface as runtime errors.
- `x == 0` and infinity handling are specialized locally and could diverge from backend behavior on unusual targets.

## Test/build signals
- `#if hasmathfunc(jn)` and `#if hasmathfunc(yn)` show that emitted coverage depends on the target math library.
- Bounds-check branches and allocation-on-null return descriptors imply tests should exercise both caller-allocated and runtime-allocated result paths.
