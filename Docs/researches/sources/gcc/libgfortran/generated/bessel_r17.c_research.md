# Research: sources/gcc/libgfortran/generated/bessel_r17.c

## Purpose
Implements `BESSEL_JN` and `BESSEL_YN` for real kind 17, targeting IBM IEEE128 or quad-precision style backends.

## Important APIs/Data Structures
- Exported functions `bessel_jn_r17` and `bessel_yn_r17`.
- Result descriptor `gfc_array_r17`.
- `MATHFUNC` chooses `__*ieee128`, `*f128`, or `*q` symbols based on `POWER_IEEE128` and `GFC_REAL_17_USE_IEC_60559`.

## Control Flow
The functions allocate a one-dimensional return descriptor when absent, validate extents in bounds-check mode, and then fill results by recurrence. `bessel_jn_r17` uses backward recurrence from the largest requested orders; `bessel_yn_r17` uses forward recurrence from the smallest orders, preserving infinity behavior at the singular point. The file contains `#if 1 /* FIXME: figure this out later. */` guards around both exports, signaling unfinished portability decisions despite active compilation.

## Dependencies
- Requires `HAVE_GFC_REAL_17`.
- Depends on the selected quad/IEEE128 math symbol family being linkable for the target.

## Integration Points
- Backs Fortran `REAL(17)` Bessel intrinsic calls on targets that expose this nonstandard precision.
- Its backend selection is tied to configure decisions such as the `have_real_17` handling in `configure.ac`.

## Risks
- The `FIXME` comments indicate unresolved backend qualification, so portability risk is higher than for other kinds.
- Precision-model or symbol-name mismatches are likely failure points.
- The same misleading `BESSEL_JN` error text is reused in the `Y_n` extent check.

## Test/Build Signals
- Build success on targets with `HAVE_GFC_REAL_17` is the first signal that the backend symbol mapping is valid.
- Runtime tests should emphasize linkability, zero handling, and agreement with scalar Bessel values over several orders.
