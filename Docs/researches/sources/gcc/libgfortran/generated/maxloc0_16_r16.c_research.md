# Research: sources/gcc/libgfortran/generated/maxloc0_16_r16.c

## Purpose
This source implements the generated `MAXLOC` runtime for `REAL(16)` arrays with a 16-byte integer result vector. It handles the plain intrinsic, the masked intrinsic, and the scalar-mask shortcut.

## Important APIs/Data Structures
- `maxloc0_16_r16`, `mmaxloc0_16_r16`, `smaxloc0_16_r16`.
- `gfc_array_r16` source descriptors and `gfc_array_i16` output descriptors.
- `gfc_array_l1` logical mask descriptors.
- Type-specific floating macros such as `GFC_REAL_16_INFINITY`, `GFC_REAL_16_HUGE`, and optionally `GFC_REAL_16_QUIET_NAN`.

## Control Flow
- Validates the rank, allocates or checks the result descriptor, and precomputes source extents/strides.
- If any dimension is empty, fills the result vector with zeros and returns.
- The unmasked scan initializes the answer to ones, seeds `maxval` with a very small sentinel, and may run a NaN-aware bootstrap path before normal comparisons begin.
- It traverses the descriptor with a counter array and updates the returned coordinates on strict or non-strict comparisons depending on `back`.
- The masked version starts with a zero result, verifies mask extents when bounds checking is active, and only compares elements whose logical mask is true.
- The scalar-mask wrapper delegates when true and returns zeros when false.

## Dependencies
- `libgfortran.h`, `<assert.h>`, descriptor bounds helpers, `runtime_error`, `xmallocarray`, and mask normalization support.

## Integration Points
- Supports compiler-generated `MAXLOC` on quad-precision or equivalent `REAL(16)` arrays.
- Part of the generated `maxloc0_16_*` family, aligned with the `REAL(4)`, `REAL(8)`, `REAL(10)`, and `REAL(17)` siblings.

## Risks
- `REAL(16)` support is target- and libc-dependent.
- NaN handling is macro-controlled and may differ subtly across platforms.
- The generic traversal is correctness-oriented rather than performance-specialized.
- Optional bounds checking means some descriptor misuse is only caught in checking builds.

## Test/Build Signals
- Build guards: `HAVE_GFC_REAL_16` and `HAVE_GFC_INTEGER_16`.
- No local tests; practical signals are wide-floating-kind libgfortran regression coverage and successful compilation on targets that expose `REAL(16)`.
