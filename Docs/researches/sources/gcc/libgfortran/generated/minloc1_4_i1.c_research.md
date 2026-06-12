# Research: sources/gcc/libgfortran/generated/minloc1_4_i1.c

## Purpose
Generated libgfortran implementation of `MINLOC` for `INTEGER(1)` arrays, returning `INTEGER(4)` indices along the caller-selected dimension. It includes unmasked, array-masked, and scalar-masked entry points.

## Important APIs/Data Structures
- Entry points: `minloc1_4_i1`, `mminloc1_4_i1`, `sminloc1_4_i1`.
- Descriptors: `gfc_array_i1` source, `gfc_array_i4` result, `gfc_array_l1` mask, and `index_type` arrays for extents, counts, and strides.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Numeric state: `GFC_INTEGER_1 minval`, `GFC_INTEGER_4 result`, and `result2` in the masked path when `GFC_INTEGER_1_QUIET_NAN` is available.

## Control Flow
- `minloc1_4_i1` validates `DIM`, removes the reduced axis from the result descriptor, allocates `retarray` if needed, and iterates slice-by-slice with a manual multidimensional counter.
- Each slice scans with `delta = GFC_DESCRIPTOR_STRIDE(array, dim)` and applies `<` or `<=` depending on `back`, so tie handling matches Fortran `BACK=` semantics.
- `mminloc1_4_i1` first finds the first true mask element in each slice, then continues minimum updates only on masked-in elements; when `QUIET_NAN` support exists it preserves the first eligible position in `result2`.
- `sminloc1_4_i1` is a wrapper: it delegates to `minloc1_4_i1` if the scalar mask is absent or true, otherwise it writes zero to every result element.

## Dependencies
- Compiles only under `HAVE_GFC_INTEGER_1` and `HAVE_GFC_INTEGER_4`.
- Depends on `libgfortran.h` and `<assert.h>`.
- Uses optional `GFC_INTEGER_1_INFINITY/HUGE` and `GFC_INTEGER_1_QUIET_NAN` macros to seed comparisons.

## Integration Points
- Exported through `export_proto(...)` for front-end lowered `MINLOC(array, dim, mask, back)` calls.
- Reuses the shared generated reduction skeleton used across numeric `minloc1_*` files.
- Participates in runtime bounds checking via `compile_options.bounds_check`.

## Risks
- Generated duplication increases the chance of sibling files drifting if regeneration is incomplete.
- Behavior around NaN-like macros is target-dependent even though this is an integer specialization.
- The result uses 1-based indices and zero as the masked-out sentinel, which must stay aligned with caller expectations.

## Test/Build Signals
- Successful compilation depends on the feature guard and availability of the libgfortran descriptor helpers.
- Runtime diagnostics cover bad `DIM`, rank mismatches, unsupported mask logical sizes, and optional extent checks.
- No file-local tests are present; validation is expected through libgfortran's broader intrinsic test coverage.
