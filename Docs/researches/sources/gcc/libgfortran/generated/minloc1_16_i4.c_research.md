# Research: sources/gcc/libgfortran/generated/minloc1_16_i4.c

## Purpose
This file is the `INTEGER(4)` instantiation of the dimension-reducing `MINLOC` runtime helper, returning `INTEGER(16)` indices. It provides `minloc1_16_i4`, `mminloc1_16_i4`, and `sminloc1_16_i4`.

## Important APIs/data structures
- `gfc_array_i4` carries the source descriptor; `gfc_array_i16` carries the destination descriptor.
- Iteration state arrays encode the collapsed shape after removing the reduction dimension.
- `GFC_INTEGER_4_INFINITY` or `GFC_INTEGER_4_HUGE` serves as the initial minimum sentinel.
- Shape and mask validation route through `bounds_ifunction_return` and `bounds_equal_extents` when bounds checking is enabled.

## Control flow
- `minloc1_16_i4` zero-bases `DIM`, validates it, computes reduction-axis extent and stride, and prepares reduced extents/strides for all remaining dimensions.
- It creates the return descriptor lazily and exits early if the output would contain a zero extent.
- The outer loop enumerates every slice orthogonal to the reduced axis; the inner scan walks the reduced axis and updates the 1-based result index when a smaller value is found.
- `back` changes comparison from strict `<` to non-strict `<=`, which selects the last equal minimum.
- `mminloc1_16_i4` adds a lockstep mask scan and zero result when no element in the slice satisfies the mask.
- `sminloc1_16_i4` is a scalar-mask fast path that delegates on true masks and zero-fills on false masks.

## Dependencies
- `libgfortran.h` for runtime descriptors, allocation helpers, branch prediction macros, mask normalization, and diagnostics.
- `<assert.h>` from the generated template.

## Integration points
- Invoked by libgfortran for `MINLOC` over default-width integer arrays when the requested result kind is 16.
- Aligns with the same template contract as the other `minloc1_16_*` reducers, which makes cross-file behavior intentionally uniform.
- Uses descriptor metadata rather than contiguous-layout assumptions, so it integrates with array sections and strided temporaries.

## Risks
- Manual slice traversal can be hard to reason about for array sections with unusual strides.
- Any discrepancy between the reduced-rank output descriptor and the source slice layout can surface as silent corruption when bounds checking is off.
- Generator-wide changes to tie or first-valid-element logic would affect this file and all siblings simultaneously.

## Test/build signals
- File is built only when `HAVE_GFC_INTEGER_4` and `HAVE_GFC_INTEGER_16` are defined.
- Observable behaviors to test are invalid `DIM`, all-false masked slices, scalar false mask zero fill, and tie-handling on repeated minima.
- The presence of both masked forms suggests front-end lowering can choose among multiple call signatures that should all agree on results.
