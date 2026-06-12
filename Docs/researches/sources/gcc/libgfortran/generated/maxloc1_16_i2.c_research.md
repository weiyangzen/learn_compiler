# Research: sources/gcc/libgfortran/generated/maxloc1_16_i2.c

## Purpose
Implements the dimension-reducing libgfortran `MAXLOC` specialization for `INTEGER(KIND=2)` input with 16-byte result indices. It finds the maximal element position along the requested dimension for each remaining slice, with support for `BACK`, array masks, and scalar masks.

## Important APIs/Data Structures
- Exported entry points are `maxloc1_16_i2`, `mmaxloc1_16_i2`, and `smaxloc1_16_i2`.
- `gfc_array_i16` holds the result indices; `gfc_array_i2` is the input descriptor; `gfc_array_l1` is the optional mask descriptor.
- `pdim` selects the reduction dimension, and descriptor metadata flows through `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET`.
- Runtime support uses `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `runtime_error`, and `compile_options.bounds_check`.

## Control Flow
The routine converts the user dimension to zero-based form, validates it, derives the scan length and stride for that dimension, and constructs collapsed stride/extent arrays for the remaining dimensions. It allocates or checks the reduced-rank result descriptor and returns immediately when an output extent is zero. Each outer-loop slice scans linearly along the reduced dimension, using a signed sentinel (`-INFINITY` or `-HUGE-1`) and updating the result index when `>` or `>=` succeeds according to `back`. The masked variant advances a normalized logical mask in lockstep and returns `0` if a slice has no selected elements. The scalar-mask wrapper either delegates or fills the result array with zeros.

## Dependencies
Depends on `libgfortran.h` and `assert.h`. Compilation is gated by `HAVE_GFC_INTEGER_2` and `HAVE_GFC_INTEGER_16`, with optional branches for `GFC_INTEGER_2_INFINITY`, `GFC_INTEGER_2_QUIET_NAN`, and `HAVE_GFC_LOGICAL_16`.

## Integration Points
Called by compiler-lowered `MAXLOC` reductions on 2-byte integer arrays when the result index kind is 16. It integrates with libgfortran’s shared descriptor ABI, bounds checks, and logical-mask normalization.

## Risks
Dimension collapsing is subtle because the return descriptor rank is one less than the source rank. Integer template code still carries optional `QUIET_NAN` scaffolding, which is easy to overlook during maintenance. Noncontiguous slices and zero-selected mask slices are sensitive edge cases.

## Test/Build Signals
No standalone tests are embedded here. Strong signals are feature-gated compilation, runtime tests that vary `dim` and `back`, and bounds-check runs covering return-shape verification and mask-extent mismatches.
