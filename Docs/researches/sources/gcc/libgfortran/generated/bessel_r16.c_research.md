# Research: sources/gcc/libgfortran/generated/bessel_r16.c

## Purpose
Provides `BESSEL_JN` and `BESSEL_YN` implementations for real kind 16, adapting to multiple underlying extended-precision math ABIs.

## Important APIs/Data Structures
- Exported functions `bessel_jn_r16` and `bessel_yn_r16`.
- `gfc_array_r16` result descriptor.
- `MATHFUNC` selection logic chooses `f128`, `q`, or `l` suffixed libc functions depending on `GFC_REAL_16_IS_FLOAT128` and `GFC_REAL_16_USE_IEC_60559`.

## Control Flow
The code follows the same array-allocation and recurrence pattern as other Bessel variants. For `J_n`, it handles `x == 0`, seeds from the highest requested orders, and runs backward recurrence. For `Y_n`, it handles the singular zero case, seeds from the lowest requested orders, and runs forward recurrence while preserving negative infinity if it is already reached. The main distinction is which scalar math functions are called for kind-16 operations.

## Dependencies
- Requires `HAVE_GFC_REAL_16`.
- Each entry point compiles when either float128 support is in use or the platform exposes the long-double Bessel routines through `HAVE_JNL`/`HAVE_YNL`.

## Integration Points
- Supports `REAL(16)` Fortran Bessel intrinsics.
- Tight coupling exists between configure-time type-model decisions and the `MATHFUNC` backend selected here.

## Risks
- ABI mismatches between `REAL(16)` representation and chosen libc entry points would yield wrong answers or link failures.
- The mislabelled `BESSEL_JN` extent error message also appears in the `Y_n` path.

## Test/Build Signals
- Macro combinations around float128 and long-double support are the main build signal.
- Numerical regression tests should cover both `J_n` and `Y_n`, plus zero handling and cross-platform ABI variants.
