# Research: sources/gcc/libgfortran/generated/minloc0_8_r4.c

## Purpose
- This generated specialization implements full-array `MINLOC` for `REAL(4)` arrays and returns coordinates as `INTEGER(8)`.
- It exports `minloc0_8_r4`, `mminloc0_8_r4`, and `sminloc0_8_r4`.

## Important APIs/Data Structures
- `gfc_array_r4 *array` is the source descriptor over `GFC_REAL_4`.
- `gfc_array_i8 *retarray` stores one-based rank coordinates as `GFC_INTEGER_8`.
- `GFC_DESCRIPTOR_*` macros plus `count[]`, `extent[]`, `sstride[]`, and `mstride[]` implement the multidimensional reduction walk.
- Floating sentinel macros and optional quiet-NaN handling come from `libgfortran.h`.

## Control Flow
- Shared setup validates rank, allocates or checks the result descriptor, and returns zeros for empty extents.
- `minloc0_8_r4` scans for the minimum `REAL(4)` value and uses `back` to choose first or last equal minima.
- `mminloc0_8_r4` adds array-mask support and preserves an all-zero result if no mask entry is true.
- `sminloc0_8_r4` handles scalar logical masks through delegation or direct zero fill.

## Dependencies
- `libgfortran.h` provides descriptors, allocation/runtime helpers, floating sentinels, mask conversion, and exported prototypes.
- `<assert.h>` is an inactive template include.
- The file only builds with `HAVE_GFC_REAL_4 && HAVE_GFC_INTEGER_8`.

## Integration Points
- Compiler-lowered `MINLOC` over `REAL(4)` arrays with 8-byte integer locations resolves to these symbols.
- The output descriptor contract is identical to other libgfortran reduction routines, including internal allocation.
- This file is the `INTEGER(8)` result analogue of `minloc0_4_r4.c`.

## Risks
- The array-masked numeric `BACK` loop appears to advance the source pointer without a matching visible mask advance in the same inner loop.
- Floating-point behavior around NaNs and infinities is partly macro-controlled and target-sensitive.
- The explicit pointer-walking logic is compact but difficult to inspect for corner-case errors.

## Test/Build Signals
- `export_proto` marks the three functions as runtime-visible helpers.
- Coverage should include NaNs, duplicates, masks with no true entries, scalar masks, and strided sections.
- This common specialization is a useful signal for whether the shared floating-point `minloc0_8_*` template is behaving correctly.
