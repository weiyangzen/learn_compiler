# Research: sources/gcc/libgfortran/generated/findloc0_c10.c

## Purpose
This generated file implements the rank-preserving `FINDLOC` intrinsic for `GFC_COMPLEX_10` arrays. It returns a rank-1 index vector naming the first or last matching element in the full array, with optional array and scalar mask entry points.

## Important APIs/Data Structures
- Exported symbols are `findloc0_c10`, `mfindloc0_c10`, and `sfindloc0_c10`.
- The result uses a `gfc_array_index_type` descriptor whose elements are 1-based subscripts, or zero when no match is found.
- Input arrays use `gfc_array_c10`; masked search uses `gfc_array_l1` plus `GFOR_POINTER_TO_L1` to normalize logical storage.
- Core helpers are `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_iforeach_return`, and `bounds_equal_extents`.

## Control Flow
- `findloc0_c10` validates that the source rank is positive, allocates the return vector if needed, zero-initializes it, then walks the whole descriptor with a manual multidimensional counter until it finds `*base == value`.
- When `back` is true it starts from the logical end of the array and writes `extent[n] - count[n]`; otherwise it scans forward and writes `count[n] + 1`.
- `mfindloc0_c10` adds parallel traversal of a logical mask descriptor and only accepts a hit when both `*mbase` and `*base == value` are true.
- `sfindloc0_c10` handles scalar logical masks: it delegates to `findloc0_c10` when the scalar mask is absent or true, otherwise it just returns an allocated all-zero result.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Compiles only under `#if defined (HAVE_GFC_COMPLEX_10)`.
- Depends on libgfortran runtime error, allocation, bounds-check, and logical-conversion helpers.

## Integration Points
- Reached from compiler-lowered `FINDLOC(array, value)` calls over complex-10 arrays with no `DIM=` argument.
- Works with optional Fortran `MASK=` forms through dedicated masked entry points rather than a single flag-driven routine.
- The descriptor-based traversal lets the same code handle slices, non-contiguous temporaries, and unusual lower bounds after front-end lowering.

## Risks
- Matching uses exact complex equality, so floating-point edge cases such as NaN components will never compare equal.
- The full-array manual counter logic is duplicated across generated kinds, which increases the blast radius of generator bugs.
- Mask support assumes only supported logical byte sizes; anything else triggers `internal_error`.

## Test/Build Signals
- `export_proto(...)` marks the three ABI entry points.
- Bounds-check hooks exist for return-shape validation and mask/array extent agreement.
- Build viability depends on targets defining `HAVE_GFC_COMPLEX_10`; no file-local tests exist.
