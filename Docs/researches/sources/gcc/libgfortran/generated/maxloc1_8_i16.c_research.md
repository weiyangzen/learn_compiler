# Research: sources/gcc/libgfortran/generated/maxloc1_8_i16.c

## Purpose
This file implements the `INTEGER(16)` source specialization of `MAXLOC`, returning `INTEGER(8)` indices. It contains the standard generated trio of plain, array-masked, and scalar-masked reducers for one-dimension-at-a-time location searches.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_8_i16`, `mmaxloc1_8_i16`, `smaxloc1_8_i16`.
- Array descriptors: `gfc_array_i16` source, `gfc_array_i8` result, `gfc_array_l1` mask.
- Descriptor helpers/macros: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`.
- Runtime services: `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Data state: `GFC_INTEGER_16 maxval`, `GFC_INTEGER_8 result`, plus the per-dimension stride and extent arrays.

## Control Flow
- `maxloc1_8_i16` normalizes the reduction dimension to zero-based indexing, derives the output shape by omitting that dimension, then allocates or validates the destination descriptor.
- The slice scan tracks the maximum `GFC_INTEGER_16` value and its 1-based location. If `back` is false it keeps the first maximum; if true it keeps the last maximum within the slice.
- `mmaxloc1_8_i16` adds mask-kind normalization and extent checking, then performs the same scan only across elements whose mask value is true.
- `smaxloc1_8_i16` either delegates directly to the plain reducer or emits all-zero results when the scalar mask is false.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Enabled only under `HAVE_GFC_INTEGER_16` and `HAVE_GFC_INTEGER_8`.
- Depends on the libgfortran descriptor ABI and runtime support routines for allocation, shape validation, and diagnostics.

## Integration Points
- Used by Fortran front-end lowering of `MAXLOC` on `INTEGER(16)` arrays with `INTEGER(8)` result kind.
- Compatible with both array masks and scalar masks through the separate `m...` and `s...` entry points.
- The result descriptor rank is always input rank minus one, so callers must pass descriptors consistent with that contract.

## Risks
- Wide-integer support is platform-dependent, so this variant only exists where the corresponding `HAVE_GFC_*` macros are defined.
- Any mismatch between caller-built descriptors and the runtime’s shape expectations triggers runtime errors; silent misuse below that layer remains risky.
- Like other generated files, local manual changes would be fragile unless mirrored in the code generator.

## Test/Build Signals
- Entry points are exported with `export_proto(...)`.
- Build-time availability is enforced by preprocessor guards for the source and result kinds.
- Runtime validation covers invalid `DIM`, wrong result rank/extents, and mask/array extent mismatches, but the file contains no standalone unit tests.
