# Research: sources/gcc/libgfortran/generated/minloc1_4_i8.c

## Purpose
Generated libgfortran implementation of `MINLOC` for `INTEGER(8)` arrays, returning `INTEGER(4)` indices along the reduction dimension. The file includes the unmasked, array-masked, and scalar-masked forms.

## Important APIs/Data Structures
- Entry points: `minloc1_4_i8`, `mminloc1_4_i8`, `sminloc1_4_i8`.
- Descriptors: `gfc_array_i8` source, `gfc_array_i4` result, `gfc_array_l1` mask, and `index_type` work arrays.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Numeric state: `GFC_INTEGER_8 minval`, `GFC_INTEGER_4 result`, and `result2` for the masked quiet-NaN path.

## Control Flow
- `minloc1_4_i8` validates `DIM`, derives the lower-rank result shape, allocates `retarray` lazily, and traverses all unreduced slices using manual count and stride arrays.
- The inner loop compares `INTEGER(8)` candidates and updates the stored index; `back` decides whether equal minima should replace earlier hits.
- `mminloc1_4_i8` normalizes logical mask layout, filters comparisons by mask truth values, and returns zero when no element in a slice is selected by the mask.
- `sminloc1_4_i8` delegates to the unmasked implementation for a true or missing scalar mask, and otherwise writes zeros across the result array.

## Dependencies
- Compiles only under `HAVE_GFC_INTEGER_8` and `HAVE_GFC_INTEGER_4`.
- Depends on `libgfortran.h` and `<assert.h>`.
- Uses optional `GFC_INTEGER_8_INFINITY/HUGE` and `GFC_INTEGER_8_QUIET_NAN` macros for comparison seeding.

## Integration Points
- Exported for libgfortran callers implementing `MINLOC` over 8-byte integer data.
- Shares the common generated reduction template with other numeric variants, keeping integration behavior consistent across kinds.
- Optional bounds checking ties it into global runtime diagnostics.

## Risks
- The result kind is still 4-byte integer, so very large locations are not represented by this specialization.
- Mask reinterpretation through `GFOR_POINTER_TO_L1` assumes supported logical storage widths and aborts otherwise.
- Generated code duplication makes maintenance errors likely if fixes are not regenerated across the family.

## Test/Build Signals
- Build signal is the feature guard plus exported symbols.
- Runtime checks cover bad dimensions, result-rank mismatches, unsupported logical mask sizes, and optional equal-extent verification.
- No direct tests are embedded in the file.
