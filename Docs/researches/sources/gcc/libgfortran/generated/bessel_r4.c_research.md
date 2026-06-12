# Research: sources/gcc/libgfortran/generated/bessel_r4.c

## Purpose
Implements array-valued `BESSEL_JN` and `BESSEL_YN` for real kind 4 using recurrence over scalar libc Bessel functions.

## Important APIs/Data Structures
- Exported functions `bessel_jn_r4` and `bessel_yn_r4`.
- Result descriptor `gfc_array_r4`.
- Math backend macro `MATHFUNC(funcname) funcname ## f`, dispatching to `jnf` and `ynf`.
- Descriptor helpers and runtime checks from `libgfortran.h`.

## Control Flow
Each function allocates a one-dimensional result array of length `n2 - n1 + 1` when needed and validates preallocated extents under bounds checking. `bessel_jn_r4` seeds the highest orders with `jnf(n2, x)` and `jnf(n2 - 1, x)`, then runs backward recurrence to fill lower orders; `x == 0` is handled as `J_0 = 1`, higher orders `0`. `bessel_yn_r4` seeds the lowest orders with `ynf(n1, x)` and `ynf(n1 + 1, x)`, then runs forward recurrence; `x == 0` produces negative infinity or huge negative fallback values.

## Dependencies
- Built under `HAVE_GFC_REAL_4`.
- Individual entry points depend on `HAVE_JNF` and `HAVE_YNF`, which come from configure-time math probes.

## Integration Points
- Runtime support for Fortran `BESSEL_JN`/`BESSEL_YN` transformational intrinsics on `REAL(4)`.
- Depends on `configure.ac` math detection so missing libc support can remove one or both exports.

## Risks
- Numerical stability follows the chosen recurrence direction and the quality of the platform libc Bessel functions.
- The bounds-check error message in `bessel_yn_r4` still says `BESSEL_JN`, which can confuse diagnosis.
- `x == 0` special handling must match language expectations for singular `Y_n`.

## Test/Build Signals
- `HAVE_JNF`/`HAVE_YNF` macros indicate whether the entry points compile.
- Bounds-check runs expose descriptor extent mismatches.
- Numerical tests should compare multiple orders, zero input handling, and recurrence consistency across the returned vector.
