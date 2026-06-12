# Research: sources/gcc/libgfortran/generated/minloc1_8_m1.c

## Purpose
This file implements the generated `MINLOC` runtime specialization for `UNSIGNED INTEGER(1)`-style source data (`GFC_UINTEGER_1`) with `INTEGER(8)` location results. It provides plain, array-masked, and scalar-masked reductions across a specified dimension.

## Important APIs/data structures
- Exported functions:
  - `minloc1_8_m1`
  - `mminloc1_8_m1`
  - `sminloc1_8_m1`
- Main descriptor types:
  - `gfc_array_m1` for the source
  - `gfc_array_i8` for result locations
  - `gfc_array_l1` for masks
- Shared helpers:
  - `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`
  - `GFC_DIMENSION_SET`, `xmallocarray`
  - `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`
  - `GFOR_POINTER_TO_L1`

## Control flow
- The unmasked routine validates `DIM`, computes the reduced-axis length and stride, and builds the result descriptor with one fewer rank than the source.
- It then walks every retained-dimension slice and scans the reduced line to find the minimum unsigned byte value, writing the winning 1-based index into the `INTEGER(8)` result.
- `back` chooses whether equal minima prefer the earliest or latest location.
- Initial comparison state comes from `GFC_UINTEGER_1_INFINITY` or `GFC_UINTEGER_1_HUGE`, with optional `GFC_UINTEGER_1_QUIET_NAN` generator support.
- `mminloc1_8_m1` adds synchronized mask traversal. It converts the mask storage to logical-1 form, enforces extent equality in checked builds, skips masked-out elements, and stores `0` when no candidate remains.
- `sminloc1_8_m1` either delegates to the base routine or fills the whole output with zeros when the scalar mask is false.

## Dependencies
- Requires `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_8`.
- Uses libgfortran descriptor and allocation/runtime facilities.
- Logical width conversion depends on supported mask kinds and optional `HAVE_GFC_LOGICAL_16`.

## Integration points
- Used when GNU Fortran lowers `MINLOC` on unsigned one-byte array data to a kind-8 result location.
- Tracks the same generator pattern as the other numeric `minloc1_8_*` files, making it part of a broad specialization matrix.
- Integrates with runtime bounds checking instead of performing ad hoc shape management.

## Risks
- Unsigned element semantics differ from the signed `i1` specialization even though the traversal logic is identical, so generator substitutions must preserve the correct type macros.
- Results are still 1-based `INTEGER(8)` values and become zero when no element qualifies.
- Mask-kind failures are runtime fatal.
- The file is generated duplication, so subtle generator defects can propagate across the whole unsigned family.

## Test/build signals
- Useful signals:
  - target builds with `HAVE_GFC_UINTEGER_1`,
  - `MINLOC` reductions over unsigned byte arrays,
  - `BACK` tie resolution,
  - array masks with empty selections,
  - scalar false masks and bounds-check diagnostics.
