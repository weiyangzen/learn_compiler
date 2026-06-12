# Research: sources/gcc/libgfortran/generated/minloc1_8_i1.c

## Purpose
This generated libgfortran runtime unit implements the `MINLOC` intrinsic for rank-reducing array results where the input element type is `INTEGER(1)` and the returned location values are `INTEGER(8)`. It covers the plain reduction, array-mask reduction, and scalar-mask reduction forms that the Fortran front end lowers into runtime calls.

## Important APIs/data structures
- Exported entry points:
  - `minloc1_8_i1`: unmasked reduction across a selected dimension.
  - `mminloc1_8_i1`: reduction with an array `MASK`.
  - `sminloc1_8_i1`: reduction with a scalar logical mask.
- Descriptors and helpers from `libgfortran.h`:
  - `gfc_array_i1`, `gfc_array_i8`, `gfc_array_l1`
  - `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`
  - `GFC_DIMENSION_SET`, `bounds_ifunction_return`, `bounds_equal_extents`
  - `xmallocarray`, `runtime_error`, `GFOR_POINTER_TO_L1`
- Local state arrays:
  - `count[]` tracks the current position in the outer iteration space.
  - `extent[]` stores the retained-dimension extents after removing `DIM`.
  - `sstride[]`, `dstride[]`, `mstride[]` hold source, destination, and mask strides.

## Control flow
- `minloc1_8_i1` validates `DIM`, derives the source length and strides, and reshapes or validates the result descriptor so its rank is one less than the source.
- It walks every slice orthogonal to `DIM`, scans along the reduced dimension, and writes a 1-based location into the destination array.
- The `back` argument controls tie-breaking:
  - `false`: first strictly smallest element wins.
  - `true`: last equal smallest element wins.
- For builds with `GFC_INTEGER_1_QUIET_NAN`, the scan has an initial phase that captures the first comparable element and preserves a fallback index if the scan never improves beyond NaN-like sentinel behavior.
- `mminloc1_8_i1` first normalizes logical mask storage to `LOGICAL(1)`, validates mask extents under bounds checking, and then performs the same slice iteration while skipping masked-out elements. If no element in a slice is selected, it stores `0`.
- `sminloc1_8_i1` is a fast path:
  - if the scalar mask is null or true, it delegates to `minloc1_8_i1`;
  - if false, it builds or validates the destination descriptor and fills the whole result array with zeroes.

## Dependencies
- Compile-time gating: `HAVE_GFC_INTEGER_1` and `HAVE_GFC_INTEGER_8`.
- Runtime descriptor semantics from libgfortran.
- Optional logical-width support via `HAVE_GFC_LOGICAL_16`.
- Optional floating/NaN-style comparison scaffolding via `GFC_INTEGER_1_INFINITY`, `GFC_INTEGER_1_HUGE`, and `GFC_INTEGER_1_QUIET_NAN`.

## Integration points
- Called by front-end-generated libgfortran lowering for `MINLOC(array, dim=..., back=...)` over `INTEGER(1)` arrays when the result kind is 8.
- Shares a generated implementation pattern with the sibling `minloc1_8_*` files for other element kinds, so generator changes likely affect this file in lockstep.
- Interacts with descriptor allocation and bounds-check infrastructure rather than owning storage policy itself.

## Risks
- The code is descriptor- and stride-heavy; incorrect front-end descriptors or generator bugs would surface as wrong slice traversal rather than obvious crashes.
- Mask normalization accepts only logical sizes 1, 2, 4, 8, and optionally 16; anything else is treated as a runtime error.
- Zero-sized extents return early, and masked slices with no true entries produce zero; callers must rely on Fortran `MINLOC` semantics rather than assuming a valid positive index always exists.
- The NaN/sentinel path is macro-dependent, so behavior can vary across target configurations.

## Test/build signals
- The file is generated and conditionally compiled, so its presence alone does not guarantee the entry points are built on every target.
- Useful validation signals are:
  - `MINLOC` over `INTEGER(1)` arrays with `DIM` reductions.
  - `BACK=.true.` tie-breaking tests.
  - array-mask and scalar-mask cases, especially all-false masks.
  - bounds-check builds that verify return-rank and mask-extent diagnostics.
