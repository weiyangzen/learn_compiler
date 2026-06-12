# Research: sources/gcc/libgfortran/generated/minloc1_16_r10.c

## Purpose
This file implements dimension-wise `MINLOC` for `REAL(10)` arrays, returning `INTEGER(16)` positions. It exports `minloc1_16_r10`, `mminloc1_16_r10`, and `sminloc1_16_r10`.

## Important APIs/data structures
- Source values are read from `gfc_array_r10` as `const GFC_REAL_10 *`.
- Result indices live in `gfc_array_i16`; masks use `gfc_array_l1`.
- Minimum initialization uses `GFC_REAL_10_INFINITY` or `GFC_REAL_10_HUGE`.
- Optional `GFC_REAL_10_QUIET_NAN` handling changes the first-pass scan so the code can establish a valid starting element before the main comparison loop.

## Control flow
- `minloc1_16_r10` validates `DIM`, computes the reduction-axis extent and stride, and derives the reduced output shape from the remaining dimensions.
- It allocates the result array if absent and iterates one slice at a time across the non-reduced dimensions.
- For each slice, it initializes a running minimum, optionally performs a first scan to establish a non-NaN starting value, then continues with `<` or `<=` comparisons depending on `back`.
- `mminloc1_16_r10` combines that logic with an array logical mask, first finding a masked-in element to seed the search and returning zero when the entire slice is masked out.
- `sminloc1_16_r10` delegates when the scalar mask is true or omitted, and otherwise allocates/validates the output shape and writes zeros.

## Dependencies
- `libgfortran.h` for descriptor macros, allocation, runtime diagnostics, exported prototype support, and logical-mask conversion.
- `<assert.h>` from the template support set.

## Integration points
- Used by libgfortran for extended-precision real `MINLOC` reductions with 128-bit integer result kind.
- Shares the same reduction template as other numeric `minloc1_16_*` files, with floating-point-specific sentinel and NaN paths.
- Integrates with array-section descriptors through stride-based traversal rather than contiguous assumptions.

## Risks
- Floating-point NaN handling is macro-dependent; platform-specific definitions of `GFC_REAL_10_QUIET_NAN` directly influence first-element selection.
- Extended-precision `REAL(10)` support is target-specific, so this path may see less test coverage than `REAL(4)` or `REAL(8)`.
- Mask and data traversal use different stride units, which can desynchronize if descriptors are malformed.

## Test/build signals
- Build guard: `HAVE_GFC_REAL_10 && HAVE_GFC_INTEGER_16`.
- Test cases should include NaN-containing slices, all-false masks, equal minima with both `back` settings, and invalid `DIM`.
- The scalar-mask wrapper provides a separate zero-fill path that should be tested independently from the array-mask reducer.
