# Research: sources/gcc/libgfortran/generated/minloc1_4_r10.c

## Purpose
Generated libgfortran implementation of `MINLOC` for `REAL(10)` arrays, returning `INTEGER(4)` indices along the selected dimension. It provides unmasked, array-masked, and scalar-masked entry points.

## Important APIs/Data Structures
- Entry points: `minloc1_4_r10`, `mminloc1_4_r10`, `sminloc1_4_r10`.
- Descriptors: `gfc_array_r10` source, `gfc_array_i4` result, `gfc_array_l1` mask, and `index_type` arrays for count, extent, and stride tracking.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Floating-point state: `GFC_REAL_10 minval`, `GFC_INTEGER_4 result`, and masked-path `result2` when `GFC_REAL_10_QUIET_NAN` is defined.

## Control Flow
- `minloc1_4_r10` validates `DIM`, removes the reduced axis from the result descriptor, allocates `retarray` on demand, and iterates each unreduced slice with a manual odometer loop.
- The slice scan seeds `minval` from `GFC_REAL_10_INFINITY` or `HUGE`, then updates the answer using `<` or `<=` according to `back`.
- `mminloc1_4_r10` normalizes mask storage to logical(1), filters the search through true mask elements, and keeps `result2` as a fallback first-eligible location when the quiet-NaN path needs it.
- `sminloc1_4_r10` forwards to the unmasked routine for true or absent scalar masks and otherwise zero-fills the result array.

## Dependencies
- Compiles only under `HAVE_GFC_REAL_10` and `HAVE_GFC_INTEGER_4`.
- Depends on `libgfortran.h` and `<assert.h>`.
- Uses `GFC_REAL_10_INFINITY/HUGE` and optional `GFC_REAL_10_QUIET_NAN` feature macros.

## Integration Points
- Exported for front-end lowered `MINLOC` calls on extended-precision real data.
- Shares its generated reduction structure with the other real and integer variants, so ABI shape and traversal semantics stay consistent.
- Runtime bounds checking and descriptor verification are inherited from libgfortran's common helpers.

## Risks
- `REAL(10)` availability is target-specific, which can make this specialization disappear on platforms without the kind.
- NaN handling is heavily macro-dependent and can be a source of cross-platform semantic differences.
- The file is generated; hand edits risk divergence from the template used by adjacent real specializations.

## Test/Build Signals
- Build success is controlled by the feature guard and symbol export.
- Runtime checks catch invalid dimensions, result-rank mismatches, unsupported logical mask sizes, and optional extent mismatches.
- No self-contained tests are present in the file.
