# Research: sources/gcc/libgfortran/generated/findloc0_s4.c

## Purpose
This generated file implements the rank-preserving `FINDLOC` intrinsic for 4-byte character storage (`gfc_array_s4`, effectively kind-4 characters). It returns a rank-1 index vector naming the first or last string element equal to the search value, with optional array and scalar mask entry points.

## Important APIs/Data Structures
- Exported symbols are `findloc0_s4`, `mfindloc0_s4`, and `sfindloc0_s4`.
- The result uses a `gfc_array_index_type` descriptor whose elements are 1-based subscripts, or zero when no match is found.
- Input arrays use `gfc_array_s4`; the compared value is passed as `GFC_UINTEGER_4 *` together with `len_array` and `len_value`.
- String comparison is delegated to `compare_string_char4`; masked search uses `gfc_array_l1` plus `GFOR_POINTER_TO_L1` to normalize logical storage.

## Control Flow
- `findloc0_s4` validates rank, allocates the return vector when needed, zero-initializes it, and traverses the whole array descriptor with a manual multidimensional counter.
- Each candidate element is treated as a fixed-length record at `base`, and equality is decided by `compare_string_char4(len_array, base, len_value, value) == 0`.
- `back` chooses reverse or forward traversal, with the result vector filled as `extent[n] - count[n]` for reverse hits and `count[n] + 1` for forward hits.
- `mfindloc0_s4` mirrors the same traversal but only accepts matches where the parallel mask element is true, while `sfindloc0_s4` either delegates to the unmasked routine or returns an all-zero vector when the scalar mask is false.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Compiles only under `#if defined (HAVE_GFC_UINTEGER_4)`.
- Depends on libgfortran character-kind-4 comparison, allocation, bounds-check, runtime-error, and logical-conversion helpers.

## Integration Points
- Reached from compiler-lowered `FINDLOC` over kind-4 character arrays without a `DIM=` argument.
- The explicit `len_array` and `len_value` parameters tie this runtime helper to front-end character length lowering.
- Masked entry points support both array masks and scalar logical masks without changing the primary search loop ABI.

## Risks
- All comparisons are exact fixed-length character comparisons, so padding and length normalization semantics are entirely delegated to `compare_string_char4`.
- The code multiplies descriptor strides by `len_array`, making incorrect element length metadata immediately dangerous.
- Mask support assumes only supported logical byte sizes; anything else triggers `internal_error`.

## Test/Build Signals
- `export_proto(...)` marks the three ABI entry points.
- Bounds-check hooks validate the return descriptor shape and mask/array extent agreement.
- Build viability depends on targets defining `HAVE_GFC_UINTEGER_4`; no file-local tests exist.
