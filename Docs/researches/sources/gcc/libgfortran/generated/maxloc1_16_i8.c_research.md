# Research: sources/gcc/libgfortran/generated/maxloc1_16_i8.c

## Purpose
Implements the dimension-reducing libgfortran `MAXLOC` specialization for `INTEGER(KIND=8)` input with 16-byte result indices. It reduces along a caller-specified dimension and returns the maximal 1-based location per remaining slice, with masked and scalar-mask support plus `BACK`.

## Important APIs/Data Structures
- Entry points are `maxloc1_16_i8`, `mmaxloc1_16_i8`, and `smaxloc1_16_i8`.
- `gfc_array_i16` is the result descriptor, `gfc_array_i8` is the source descriptor, and `gfc_array_l1` carries optional logical masks.
- The implementation relies on `pdim`, `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `runtime_error`.

## Control Flow
The routine first rewrites `pdim` to zero-based indexing and validates it. It then computes the reduced-dimension length and stride, collapses the remaining dimensions into stride/extent tables, and allocates or verifies the reduced-rank result descriptor. If any retained extent is zero, it returns immediately. The outer traversal iterates every non-reduced slice; the inner loop scans along the reduced dimension, using a signed sentinel and updating the 1-based result index whenever the current value is greater, or equal when `back` is true. The masked routine performs the same scan while walking a normalized logical mask and stores `0` when no source element is selected. The scalar-mask routine delegates on true or null masks and otherwise zero-fills the output.

## Dependencies
Depends on `libgfortran.h` and `assert.h`. Build guards require `HAVE_GFC_INTEGER_8` and `HAVE_GFC_INTEGER_16`, with optional branches for `GFC_INTEGER_8_INFINITY`, `GFC_INTEGER_8_QUIET_NAN`, and `HAVE_GFC_LOGICAL_16`.

## Integration Points
This specialization is used by compiler-lowered Fortran `MAXLOC` on 8-byte integer arrays with 16-byte index results. It integrates with libgfortran’s common reduced-rank descriptor allocation and bounds-checking helpers.

## Risks
Correctness depends on precise `dim` collapsing and stride arithmetic for noncontiguous slices. The generated integer template carries optional first-hit scaffolding that can be easy to misread. Since the output rank is lower than the input rank, return-descriptor mismatches are a realistic failure mode.

## Test/Build Signals
The file has no built-in tests. Confidence comes from gated compilation, runtime coverage across legal dimensions and `BACK` settings, and bounds-check tests that stress shape validation, mask extents, and empty slices.
