# Research: sources/gcc/libgfortran/generated/bessel_r8.c

## Purpose
Implements the `REAL(8)` array forms of `BESSEL_JN` and `BESSEL_YN` using the platform’s double-precision Bessel functions and recurrence.

## Important APIs/Data Structures
- Exported entry points `bessel_jn_r8` and `bessel_yn_r8`.
- Result descriptor `gfc_array_r8`.
- `MATHFUNC(funcname) funcname`, mapping directly to `jn` and `yn`.

## Control Flow
The functions allocate a result vector for orders `n1..n2`, then validate shape under bounds checks. `bessel_jn_r8` treats zero input specially, seeds the top end with `jn`, and walks backward to lower orders. `bessel_yn_r8` seeds the low end with `yn`, treats `x == 0` as negative infinity or huge negative values, and walks forward to higher orders.

## Dependencies
- Built under `HAVE_GFC_REAL_8`.
- Per-function availability is governed by `HAVE_JN` and `HAVE_YN`.

## Integration Points
- Used for `REAL(8)` Fortran Bessel transformational intrinsics.
- Configuration probes in `configure.ac` determine whether these exports exist.

## Risks
- Numerical quality depends on libc `jn`/`yn` behavior and recurrence stability.
- The `Y_n` path shares the incorrect `BESSEL_JN` extent error label.

## Test/Build Signals
- Compile-time macros signal availability of the libc Bessel backends.
- Regression tests should verify order range filling, zero singular behavior, and extent validation.
