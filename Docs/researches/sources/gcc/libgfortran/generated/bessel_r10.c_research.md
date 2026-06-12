# Research: sources/gcc/libgfortran/generated/bessel_r10.c

## Purpose
Implements `BESSEL_JN` and `BESSEL_YN` vector-returning runtime support for real kind 10 values.

## Important APIs/Data Structures
- Exported functions `bessel_jn_r10` and `bessel_yn_r10`.
- Result descriptor type `gfc_array_r10`.
- `MATHFUNC(funcname) funcname ## l`, selecting long-double libc entry points such as `jnl` and `ynl`.
- Descriptor helpers and runtime checks from `libgfortran.h`.

## Control Flow
Both entry points allocate a one-dimensional result descriptor when needed and reject mismatched extents when bounds checking is active. `bessel_jn_r10` handles `x == 0` with `1,0,0,...`, seeds the highest requested orders from libc, and runs backward recurrence to fill the remaining slots. `bessel_yn_r10` treats `x == 0` as negative infinity or negative huge values, seeds the lowest orders, and uses forward recurrence for higher ones.

## Dependencies
- Enabled by `HAVE_GFC_REAL_10`.
- `bessel_jn_r10` additionally requires `HAVE_JNL`; `bessel_yn_r10` requires `HAVE_YNL`.

## Integration Points
- Used by the Fortran runtime for `REAL(10)` Bessel transformational intrinsics.
- Availability depends on configure-time detection of long-double Bessel functions in the system math library.

## Risks
- Numerical behavior inherits platform-specific `long double` characteristics and libc implementations.
- The `bessel_yn_r10` bounds-check diagnostic still references `BESSEL_JN`, which is misleading.

## Test/Build Signals
- Compile-time feature macros reveal whether each export is present.
- Runtime tests should validate order ranges, zero-input singular handling, and shape checks on preallocated result arrays.
