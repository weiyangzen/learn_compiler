# Research: sources/gcc/libgfortran/generated/minval1_s4.c

## Purpose
Implements dimension-reducing `MINVAL` for `CHARACTER(KIND=4)` arrays. The exported entry points are `minval1_s4`, `mminval1_s4`, and `sminval1_s4`.

## Important APIs/data structures
The source and result descriptors are `gfc_array_s4`; masks use `gfc_array_l1`. The implementation depends on `index_type` loop state, `gfc_charlen_type` string lengths, descriptor helpers like `GFC_DESCRIPTOR_STRIDE`, and `compare_fcn` for lexicographic string comparison.

## Control flow
`minval1_s4` converts `pdim` to zero-based form, computes the reduced rank and per-dimension traversal metadata, allocates or validates the output descriptor, and then iterates each output element. Within each output position it walks the reduced dimension with `delta = stride * string_len`, tracks the smallest string, and copies that string to the destination; empty reductions leave a `255` fill pattern. `mminval1_s4` threads a parallel logical mask through the same walk, seeding from the first true element along the reduced axis and preserving the `255` sentinel when no true mask entry exists. `sminval1_s4` is the scalar-mask wrapper that either delegates or fills the whole result array with `255`.

## Dependencies
Built under `HAVE_GFC_UINTEGER_4 && HAVE_GFC_UINTEGER_4` and includes `libgfortran.h`, `<string.h>`, and `<assert.h>`.

## Integration points
These symbols are part of the generated libgfortran reduction runtime for character kind-4 arrays. They integrate with descriptor allocation, bounds checking, and mask descriptor normalization handled by the broader runtime.

## Risks
The comment banner still says “MAXVAL,” not `MINVAL`. Kind-4 strings rely on correct multiplication of descriptor strides by the element length, so sliced arrays are a sensitive path. Mask extent mismatches are only diagnosed when runtime bounds checking is enabled.

## Test/build signals
The file exposes dimension validation, optional bounds checks, `xmallocarray` allocation, and explicit all-false mask behavior. Useful tests cover reductions over different dimensions, empty reduced extents, all-false masks, and non-unit or negative descriptor strides.
