# Research: sources/gcc/libgfortran/generated/minloc0_4_r4.c

## Purpose
- This generated source implements full-array `MINLOC` for `REAL(4)` arrays and returns one-based coordinates as `INTEGER(4)`.
- The ABI surface consists of `minloc0_4_r4`, `mminloc0_4_r4`, and `sminloc0_4_r4`.

## Important APIs/Data Structures
- `gfc_array_r4 *array` is the source descriptor over `GFC_REAL_4`.
- `gfc_array_i4 *retarray` stores the final coordinate vector as `GFC_INTEGER_4`.
- Descriptor metadata is consumed through `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and `GFC_DIMENSION_SET`.
- `count[]`, `extent[]`, `sstride[]`, and `mstride[]` implement the flattened multidimensional iteration.

## Control Flow
- The functions reject invalid rank, allocate or validate the result descriptor, and return all zeros when any extent is empty.
- `minloc0_4_r4` initializes `minval` from `GFC_REAL_4_INFINITY` or `GFC_REAL_4_HUGE`, optionally handles the quiet-NaN bootstrap case, and updates coordinates on minima. `back` uses `<=` rather than `<` to select the last equal minimum.
- `mminloc0_4_r4` adds element-wise masking and starts from an all-zero destination to encode “no true mask entry yet.”
- `sminloc0_4_r4` is the scalar-mask adapter, avoiding a full scan when the scalar mask is false.

## Dependencies
- `libgfortran.h` provides the descriptor ABI, runtime helpers, floating sentinels, and mask conversion helpers.
- `<assert.h>` is included but not actively used.
- The file is compiled only when `HAVE_GFC_REAL_4` and `HAVE_GFC_INTEGER_4` are defined.

## Integration Points
- GCC lowers `MINLOC` over full `REAL(4)` arrays to these symbols for default integer results.
- These routines follow libgfortran’s shared output-descriptor contract, including internal allocation.
- Any generator fix around NaN handling, masking, or tie-breaking will likely touch this file and every sibling specialization.

## Risks
- The masked numeric `back` loop appears to advance `base` but not `mbase` in the inner iteration, creating a visible risk of applying one mask element to many source elements.
- Floating-point corner cases depend on the target’s `REAL(4)` macro definitions and NaN support.
- Manual pointer and carry logic can be hard to audit when debugging wrong-location reports.

## Test/Build Signals
- `export_proto` makes the three functions visible to the runtime linker boundary inside libgfortran.
- Regression tests should hit NaN and infinity cases, masked duplicates, scalar masks, and non-contiguous slices.
- This is one of the most common `MINLOC` specializations, so failures here are a useful signal for the whole numeric template family.
