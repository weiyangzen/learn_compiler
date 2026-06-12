# Research: sources/gcc/libgfortran/generated/maxval_r4.c

## Purpose
This file is the generated `MAXVAL` implementation for `REAL(4)` arrays in libgfortran. It provides `maxval_r4`, `mmaxval_r4`, and `smaxval_r4` to cover unmasked, array-masked, and scalar-masked reductions over one chosen dimension.

## Important APIs/Data Structures
- `gfc_array_r4` is the descriptor type for both the source array and the reduced result.
- `count[]`, `extent[]`, `sstride[]`, `dstride[]`, and `mstride[]` encode the multidimensional walk after the reduced axis is removed.
- Descriptor macros such as `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DIMENSION_SET` are used everywhere instead of raw shape metadata.
- `GFC_REAL_4_INFINITY`, `GFC_REAL_4_HUGE`, and `GFC_REAL_4_QUIET_NAN` define the reduction identity and exceptional-value behavior.

## Control Flow
`maxval_r4` converts the Fortran dimension to zero-based form, validates it, computes the collapsed result shape, allocates `retarray` when needed, then reduces each logical slice with stride-aware pointer arithmetic. The per-slice loop starts from `-INFINITY` or `-HUGE`, handles empty reduction lengths explicitly, and uses a generated quiet-NaN branch before the ordinary `>` comparison. `mmaxval_r4` adds mask-kind normalization with `GFOR_POINTER_TO_L1`, checks array/mask extents under bounds checking, and skips elements whose logical mask is false. `smaxval_r4` is the scalar-mask fast path: true delegates to `maxval_r4`, false materializes the correctly shaped result and fills it with `-GFC_REAL_4_HUGE`.

## Dependencies
The implementation uses `libgfortran.h`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and descriptor helpers for logical-mask byte strides. It is built only when `HAVE_GFC_REAL_4` is available.

## Integration Points
The exported symbols are called from compiler-generated lowering for `MAXVAL` on `REAL(4)` operands. The code follows the standard libgfortran descriptor contract, so it integrates with caller-provided descriptors, runtime allocation, optional mask arguments, and shape checking logic elsewhere in the library.

## Risks
Result shape depends on descriptor stride metadata being correct after one dimension is removed. The masked reducer distinguishes between an all-false mask and masked NaNs, which is easy to misread if the template changes. The generated scalar-mask wrapper also contains shared-template conditionals that assume consistent preprocessor settings across variants.

## Test/Build Signals
Build success requires `HAVE_GFC_REAL_4`. Good test signals are invalid-dimension failures, rank-mismatch failures for preallocated outputs, empty-axis handling, all-false scalar and array masks, and mixed finite/NaN slices to confirm the `REAL(4)` special-value branches.
