# Research: sources/gcc/libgfortran/generated/minloc1_8_r4.c

## Purpose
This source implements the generated libgfortran `MINLOC` reduction for `REAL(4)` arrays, returning `INTEGER(8)` positions along a specified dimension. It includes the unmasked path plus array-mask and scalar-mask wrappers.

## Important APIs/data structures
- Exported runtime interfaces:
  - `minloc1_8_r4`
  - `mminloc1_8_r4`
  - `sminloc1_8_r4`
- Descriptor types:
  - `gfc_array_r4`, `gfc_array_i8`, `gfc_array_l1`
- Shared helper APIs:
  - descriptor rank/extent/stride accessors
  - `GFC_DIMENSION_SET`, `xmallocarray`
  - `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`
  - `GFOR_POINTER_TO_L1`

## Control flow
- `minloc1_8_r4` validates the input dimension, derives reduced-axis traversal state, and allocates or validates the destination descriptor.
- It iterates slice-by-slice through the unreduced dimensions and scans the `REAL(4)` values on the reduced axis, writing a 1-based minimum location to the result array.
- `back` controls whether ties keep the earliest minimum or replace it with the latest equal minimum.
- Comparison state is initialized using `GFC_REAL_4_INFINITY` or `GFC_REAL_4_HUGE`; if `GFC_REAL_4_QUIET_NAN` is available, the generated template handles NaN-sensitive candidate selection.
- `mminloc1_8_r4` adds mask traversal and stores zero for slices where no masked element is true.
- `sminloc1_8_r4` delegates for true scalar masks and otherwise zero-fills the result array after shape setup.

## Dependencies
- Requires `HAVE_GFC_REAL_4` and `HAVE_GFC_INTEGER_8`.
- Uses libgfortran descriptors, allocation, and runtime diagnostics.
- Optional logical-16 and quiet-NaN-related macros affect behavior.

## Integration points
- Used by lowered `MINLOC` expressions on single-precision real arrays.
- Shares its structure with all numeric members of the generated `minloc1_8_*` family.
- Bounds-check behavior is controlled through shared libgfortran compile options.

## Risks
- Floating-point ordering and NaN behavior are target-sensitive.
- Strided or sectioned arrays depend entirely on correct descriptor strides.
- Zero output for empty or fully masked slices may be mishandled by callers expecting positive indices.
- Generator changes affect this file and many siblings simultaneously.

## Test/build signals
- Good coverage includes:
  - `MINLOC` on `REAL(4)` arrays across different `DIM` values,
  - tie and NaN cases with `BACK` toggled,
  - mask cases with sparse and empty selections,
  - bounds-check diagnostics for result and mask mismatches.
