# Research: sources/gcc/libgfortran/generated/maxloc0_8_r10.c

## Purpose
Implements the libgfortran full-array `MAXLOC` specialization for `REAL(KIND=10)` input. It returns a rank-1 vector of 8-byte indices for the maximal element and includes masked and scalar-mask variants plus `BACK` handling for last-match selection.

## Important APIs/Data Structures
- Exported entry points are `maxloc0_8_r10`, `mmaxloc0_8_r10`, and `smaxloc0_8_r10`.
- `gfc_array_i8` carries the return indices, `gfc_array_r10` carries the source values, and `gfc_array_l1` carries optional masks.
- Descriptor/runtime machinery comes from `GFC_DESCRIPTOR_*`, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_iforeach_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `runtime_error`, and `compile_options.bounds_check`.

## Control Flow
The core path validates positive rank, allocates or verifies the result descriptor, and caches extents plus source strides. If any extent is non-positive, it returns an all-zero location vector. Otherwise it performs a manual multidimensional traversal using `count[]` rollover. For real values, `maxval` is initialized from `-INFINITY` or `-HUGE`, and an optional `QUIET_NAN` fast-start pass ensures the first comparable value seeds the search before normal `>` or `>=` comparisons continue. The masked routine adds logical-mask normalization and only considers `*mbase` true elements. The scalar-mask routine delegates when the scalar mask is true or absent and writes zeros when it is false.

## Dependencies
Depends on `libgfortran.h` and `assert.h`. It is compiled only with `HAVE_GFC_REAL_10` and `HAVE_GFC_INTEGER_8`, with optional behavior controlled by `GFC_REAL_10_INFINITY`, `GFC_REAL_10_HUGE`, `GFC_REAL_10_QUIET_NAN`, and `HAVE_GFC_LOGICAL_16`.

## Integration Points
Used by compiler-generated lowering for Fortran `MAXLOC` on kind-10 real arrays returning 8-byte indices. It must match the runtime descriptor ABI and mask semantics expected by other libgfortran array intrinsics.

## Risks
NaN handling is compile-time conditional and easy to regress because the first-pass bootstrap is subtle. Tie handling changes with `back`, and noncontiguous traversal correctness depends on descriptor stride metadata. Generated duplication increases the chance of cross-file inconsistencies.

## Test/Build Signals
There are no file-local tests. Strong signals are successful gated compilation, regression coverage for NaN-containing arrays, masked calls with no selected elements, and bounds-check builds that validate descriptor shape and stride handling.
