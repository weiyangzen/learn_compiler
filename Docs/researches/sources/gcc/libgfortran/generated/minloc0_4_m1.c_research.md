# Research: sources/gcc/libgfortran/generated/minloc0_4_m1.c

## Purpose
- This generated libgfortran specialization implements full-array `MINLOC` for `UNSIGNED(1)` inputs and returns one-based coordinates as `INTEGER(4)`.
- It exports three entry points: `minloc0_4_m1` for the unmasked reduction, `mminloc0_4_m1` for an array mask, and `sminloc0_4_m1` for a scalar logical mask.

## Important APIs/Data Structures
- `gfc_array_m1 *array` is the source descriptor over `GFC_UINTEGER_1` elements.
- `gfc_array_i4 *retarray` is a rank-1 descriptor whose length is the source rank; each slot stores one coordinate as `GFC_INTEGER_4`.
- Descriptor helpers such as `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and `GFC_DIMENSION_SET` drive shape discovery and lazy result allocation.
- `index_type count[]`, `extent[]`, `sstride[]`, and `mstride[]` hold the manual multidimensional iteration state used by the generated walker.

## Control Flow
- Each entry point validates `rank > 0`, allocates `retarray->base_addr` on demand with `xmallocarray`, and optionally performs descriptor checks when `compile_options.bounds_check` is enabled.
- Empty extents short-circuit to an all-zero result vector, matching Fortran `MINLOC` behavior for empty reductions.
- `minloc0_4_m1` initializes the result to ones, seeds `minval` from `GFC_UINTEGER_1_INFINITY` or `GFC_UINTEGER_1_HUGE`, and walks the array with pointer arithmetic. `back` selects `<=` instead of `<` so ties choose the last matching element.
- `mminloc0_4_m1` first normalizes the logical mask with `GFOR_POINTER_TO_L1`, requires mask extents to match the source, and updates the result only for true mask elements.
- `sminloc0_4_m1` is the scalar-mask fast path: `NULL` or true delegates to `minloc0_4_m1`, while false returns zeros without scanning the source array.

## Dependencies
- `libgfortran.h` supplies descriptor macros, runtime type aliases, allocator/error helpers, logical-mask conversion, and `export_proto`.
- `<assert.h>` is included by the generator template, although this specialization does not use a local assertion.
- The file is compiled only when `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_4` are defined.

## Integration Points
- GCC’s Fortran front end lowers full-array `MINLOC` on `UNSIGNED(1)` expressions to these runtime symbols when the result kind is default `INTEGER(4)`.
- The result descriptor contract is shared with the rest of libgfortran reductions: callers may pass an unallocated descriptor and let the runtime size it to the source rank.
- This file is one member of a generator-driven family, so behavior changes usually need to be reasoned about across all `minloc0_*` specializations.

## Risks
- In `mminloc0_4_m1`, the masked numeric `back` loop advances `base` inside the innermost scan but does not visibly advance `mbase` there; if no surrounding invariant compensates for that, mask/data synchronization can break.
- The walker is fully manual pointer arithmetic over arbitrary strides and ranks, so template mistakes can silently return wrong coordinates rather than trapping.
- The optional `QUIET_NAN` fast-start block adds generator complexity to a numeric family that spans both integer-like and floating-like element types.

## Test/Build Signals
- `export_proto` marks all three entry points as ABI-visible libgfortran helpers.
- Useful regression coverage should vary rank, non-contiguous slices, empty extents, array masks, scalar masks, and `BACK=.TRUE.` tie cases.
- There is no standalone executable here; build success is only meaningful inside a libgfortran configuration that defines the required kind macros.
