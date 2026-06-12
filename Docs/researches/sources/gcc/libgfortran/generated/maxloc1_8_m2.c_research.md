# Research: sources/gcc/libgfortran/generated/maxloc1_8_m2.c

## Purpose
This generated file implements `MAXLOC` over `gfc_array_m2` / `GFC_UINTEGER_2` source data, returning `INTEGER(8)` indices. It contains the standard plain, array-mask, and scalar-mask runtime entry points.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_8_m2`, `mmaxloc1_8_m2`, `smaxloc1_8_m2`.
- Descriptors: `gfc_array_m2` source, `gfc_array_i8` result, `gfc_array_l1` array mask.
- Shared helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `xmallocarray`.
- Runtime diagnostics and mask support: `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Key locals: per-dimension count/stride/extent arrays, `GFC_UINTEGER_2 maxval`, and `GFC_INTEGER_8 result`.

## Control Flow
- `maxloc1_8_m2` validates the dimension, computes the reduced shape, ensures a destination buffer exists, and scans each slice along the requested axis.
- The unmasked reduction uses unsigned comparisons and the `back` flag to decide whether later equal maxima replace earlier ones.
- `mmaxloc1_8_m2` adds array-mask handling, including logical-kind normalization and optional extent equality checks before scanning only true-mask elements.
- `smaxloc1_8_m2` is the scalar-mask wrapper that either delegates directly or fills the output with zeros when the scalar mask is false.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Built under `HAVE_GFC_UINTEGER_2` and `HAVE_GFC_INTEGER_8`.
- Relies on libgfortran’s descriptor ABI, allocation helper, logical mask conversion, and runtime error support.

## Integration Points
- Called from front-end generated code for `MAXLOC` on `m2`-kind source arrays with 8-byte index results.
- Integrates with Fortran `MASK=` semantics through dedicated array-mask and scalar-mask entry points.
- Shares the libgfortran convention that zero in the result means no valid location for that reduced slot.

## Risks
- Unsigned seeding behavior is template-driven and should be reviewed through the generator if semantics ever need to change.
- Empty extents or all-false masks resolve to zero results, which is correct but can obscure whether emptiness came from shape or mask.
- Any discrepancy in caller-supplied stride metadata directly affects iteration correctness.

## Test/Build Signals
- Symbols are exported with `export_proto(...)`.
- Compile-time feature guards indicate platform dependence on supported unsigned kinds.
- Runtime validation covers dimensions, result shape, logical mask size, and mask/source extent compatibility, but no dedicated tests are present in this file.
