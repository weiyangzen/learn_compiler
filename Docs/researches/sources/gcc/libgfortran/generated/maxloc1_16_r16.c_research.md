# Research: sources/gcc/libgfortran/generated/maxloc1_16_r16.c

## Purpose
Implements the dimension-reducing libgfortran `MAXLOC` specialization for `REAL(KIND=16)` input with 16-byte result indices. It computes the 1-based location of the maximum value along a selected dimension for every remaining slice, with support for `BACK`, array masks, and scalar masks.

## Important APIs/Data Structures
- Exported functions are `maxloc1_16_r16`, `mmaxloc1_16_r16`, and `smaxloc1_16_r16`.
- Uses `gfc_array_i16` for results, `gfc_array_r16` for source values, and `gfc_array_l1` for optional masks.
- Important helpers include `pdim`, `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `runtime_error`.

## Control Flow
The routine converts the caller’s dimension to zero-based indexing, validates it against the source rank, computes `len` and `delta` for the reduced dimension, and collapses the remaining dimensions into outer-loop metadata. It allocates or verifies the reduced-rank destination descriptor and short-circuits if any output extent is zero. The inner slice scan initializes a real sentinel from `-INFINITY` or `-HUGE`, optionally bootstraps through a `QUIET_NAN` first-hit pass, and then updates the 1-based result index whenever the current value is greater, or equal when `back` is true. The masked routine performs the same algorithm while advancing a normalized logical mask and emits `0` for slices with no selected elements. The scalar-mask wrapper either delegates or zero-fills the output.

## Dependencies
Depends on `libgfortran.h` and `assert.h`. Build guards require `HAVE_GFC_REAL_16` and `HAVE_GFC_INTEGER_16`; optional behavior depends on `GFC_REAL_16_INFINITY`, `GFC_REAL_16_HUGE`, `GFC_REAL_16_QUIET_NAN`, and `HAVE_GFC_LOGICAL_16`.

## Integration Points
Selected by compiler-lowered `MAXLOC` reductions on kind-16 real arrays with kind-16 index results. It must match libgfortran’s reduced-rank descriptor ABI and common mask handling.

## Risks
The NaN bootstrap and equality-with-`BACK` rules are the main semantic edge cases. Reduced-rank allocation and pointer rollback logic are vulnerable on strided or sectioned arrays. Because the file is generator output, direct edits risk divergence from sibling implementations.

## Test/Build Signals
The source has no standalone tests. Useful signals are successful compilation with the relevant feature guards, runtime tests on NaN-heavy and masked-empty slices, and bounds-check builds that exercise return-shape validation.
