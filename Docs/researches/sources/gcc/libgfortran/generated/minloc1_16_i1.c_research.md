# Research: sources/gcc/libgfortran/generated/minloc1_16_i1.c

## Purpose
This generated file implements the `MINLOC` intrinsic reduced along a caller-selected dimension for `INTEGER(1)` source arrays, producing `INTEGER(16)` indices. It exports `minloc1_16_i1`, `mminloc1_16_i1`, and `sminloc1_16_i1` for plain, array-masked, and scalar-masked cases.

## Important APIs/data structures
- `gfc_array_i1`, `gfc_array_i16`, and `gfc_array_l1` descriptors represent source, result, and logical mask arrays.
- `pdim` is a 1-based dimension selector converted to zero-based `dim`.
- `count[]`, `extent[]`, `sstride[]`, `dstride[]`, and `mstride[]` form the manual slice-iteration state after the reduction dimension is removed from the output rank.
- `GFC_INTEGER_1_HUGE` or `GFC_INTEGER_1_INFINITY` seeds the running minimum; optional `GFC_INTEGER_1_QUIET_NAN` support changes the first-pass selection path.
- `bounds_ifunction_return` and `bounds_equal_extents` validate result extents and mask shape when bounds checking is active.

## Control flow
- `minloc1_16_i1` computes `rank = source_rank - 1`, validates that `dim` is within range, and extracts the reduction length and stride (`delta`) for the chosen dimension.
- It builds reduced-dimension stride and extent arrays by copying dimensions before `dim` unchanged and shifting later dimensions left by one slot.
- If the destination is unallocated, it constructs a result descriptor with the reduced rank and allocates `INTEGER(16)` storage; otherwise it verifies rank and extents.
- The outer `while (continue_loop)` walks every slice orthogonal to the reduced dimension. For each slice, the inner scan advances `src += delta` across the reduced axis to compute a 1-based minimum position.
- `back` selects whether ties keep the first minimum (`<`) or the last minimum (`<=`). If `len <= 0`, the slice result is zero.
- `mminloc1_16_i1` performs the same slice walk with a parallel logical mask scan. It first finds the first true mask entry to seed `minval` and returns zero when an entire slice is masked out.
- `sminloc1_16_i1` short-circuits: true or absent scalar masks delegate to `minloc1_16_i1`; a false scalar mask allocates/validates the reduced result and writes zeros without scanning source data.

## Dependencies
- `libgfortran.h` supplies descriptor macros, allocation helpers, runtime errors, branch prediction macros, and exported prototype support.
- `<assert.h>` is included by the generated template.

## Integration points
- Used by Fortran code lowering `MINLOC(array, dim=..., kind=16)` over `INTEGER(1)` arrays.
- Depends on the libgfortran descriptor ABI and logical-mask normalization helper `GFOR_POINTER_TO_L1`.
- Matches the same generated template used for other integer, unsigned, and real element kinds, so generator consistency matters more than file-local uniqueness.

## Risks
- Dimension removal logic must stay synchronized with the descriptor ABI; an off-by-one here would corrupt result shapes or slice traversal.
- The optional `QUIET_NAN` path in an integer instantiation is template-driven and unusual, which makes it a good place to look for dead or platform-specific code paths.
- Masked execution uses byte strides via `GFC_DESCRIPTOR_STRIDE_BYTES`; incorrect mask descriptors would desynchronize data and mask traversal.
- Preallocated result descriptors are only shape-checked when bounds checking is enabled, so unchecked callers still rely on ABI correctness.

## Test/build signals
- Build is gated by `HAVE_GFC_INTEGER_1` and `HAVE_GFC_INTEGER_16`.
- Runtime signals include invalid `DIM`, zero-length reduction dimensions, all-false masked slices, and `back` tie handling.
- The explicit scalar-mask wrapper is a strong hint that tests should cover the fast path where no source traversal occurs.
