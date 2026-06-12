# Research: sources/gcc/libgfortran/generated/maxloc0_8_r16.c

## Purpose
Implements the libgfortran full-array `MAXLOC` specialization for `REAL(KIND=16)` input. It computes a rank-1 vector of 8-byte indices for the maximum element, including support for array masks, scalar masks, and `BACK` tie-breaking.

## Important APIs/Data Structures
- Main entry points: `maxloc0_8_r16`, `mmaxloc0_8_r16`, `smaxloc0_8_r16`.
- Uses `gfc_array_i8` for the result, `gfc_array_r16` for the source, and `gfc_array_l1` for optional masks.
- Relies on descriptor helpers such as `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime support comes from `xmallocarray`, `bounds_iforeach_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `runtime_error`, and `compile_options.bounds_check`.

## Control Flow
The routine validates positive rank, allocates or checks the result descriptor, and materializes stride/extent/count arrays for descriptor traversal. Any non-positive extent forces an all-zero result. The unmasked implementation then walks the whole array with explicit odometer logic and updates the output indices when a new maximum is found. Real-kind bootstrap uses `-INFINITY` or `-HUGE`, plus an optional `QUIET_NAN` first-hit pass before the normal `>` or `>=` loop. The masked routine performs the same search while advancing a normalized logical mask in parallel. The scalar-mask routine delegates for true or null masks and otherwise writes zeros.

## Dependencies
Built from `libgfortran.h` and `assert.h`. Preprocessor guards require `HAVE_GFC_REAL_16` and `HAVE_GFC_INTEGER_8`; optional branches depend on `GFC_REAL_16_INFINITY`, `GFC_REAL_16_HUGE`, `GFC_REAL_16_QUIET_NAN`, and `HAVE_GFC_LOGICAL_16`.

## Integration Points
This file serves compiler-lowered `MAXLOC` calls for kind-16 real arrays returning 8-byte indices. It plugs into the common libgfortran descriptor ABI and logical-mask conversion helpers shared by other intrinsic implementations.

## Risks
The NaN bootstrap path is subtle and differs from integer/string variants, which makes generated consistency important. `BACK` flips tie behavior, and any descriptor stride bug can silently corrupt results for sliced or transposed arrays. Because the source is generated, local fixes must be reflected in the generator or sibling files.

## Test/Build Signals
The source has no internal test harness. Relevant signals are successful compilation with the kind-16 feature guard enabled, runtime tests for NaN-heavy inputs and empty masks, and bounds-check builds that exercise descriptor validation paths.
