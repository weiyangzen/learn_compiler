# Research: sources/gcc/libgfortran/generated/minloc1_4_m2.c

## Purpose
Generated libgfortran implementation of `MINLOC` for `gfc_array_m2` unsigned integer arrays, returning `INTEGER(4)` locations along a chosen dimension. It contains unmasked, array-masked, and scalar-masked forms.

## Important APIs/Data Structures
- Entry points: `minloc1_4_m2`, `mminloc1_4_m2`, `sminloc1_4_m2`.
- Descriptors: `gfc_array_m2` source, `gfc_array_i4` result, `gfc_array_l1` mask, and `index_type` scratch arrays.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Numeric state: `GFC_UINTEGER_2 minval`, `GFC_INTEGER_4 result`, plus `result2` in the masked quiet-NaN path.

## Control Flow
- `minloc1_4_m2` validates `DIM`, computes extents for the result rank, allocates `retarray` when needed, and advances through outer slices with explicit count and stride arrays.
- The inner scan compares `GFC_UINTEGER_2` values and uses `back` to select either the first or last equal minimum.
- `mminloc1_4_m2` remaps supported logical masks to logical(1), filters comparisons through `*msrc`, and returns zero for slices without any true mask entry.
- `sminloc1_4_m2` delegates to the unmasked path when allowed and otherwise fills the result descriptor with zeros.

## Dependencies
- Compiles only under `HAVE_GFC_UINTEGER_2` and `HAVE_GFC_INTEGER_4`.
- Depends on `libgfortran.h` and `<assert.h>`.
- Uses `GFC_UINTEGER_2_INFINITY/HUGE` and optional `GFC_UINTEGER_2_QUIET_NAN` macros.

## Integration Points
- Exported for libgfortran's lowered `MINLOC` implementation.
- Uses the shared generated reduction template common across all numeric specializations.
- Tied into runtime descriptor safety and optional bounds checking.

## Risks
- The mask-size conversion is runtime-checked, so unexpected logical storage widths fail late.
- Generated-code duplication raises maintenance risk across the `m*` family.
- The file depends on callers understanding that zero means "no masked answer" and positive values are 1-based locations.

## Test/Build Signals
- Build signal is the feature guard plus export of the three entry points.
- Runtime checks report invalid dimensions, result-rank mismatches, logical mask-size errors, and optional extent mismatches.
- No dedicated tests are present in the file.
