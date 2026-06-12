# Research: sources/gcc/libgfortran/generated/findloc1_i16.c

## Purpose
Provides the `FINDLOC` DIM-reduction implementation for `INTEGER(16)` arrays, including unmasked, array-masked, and scalar-mask variants. It is the 128-bit integer specialization of the same generated runtime pattern used by other numeric kinds.

## Important APIs/Data Structures
- `findloc1_i16`, `mfindloc1_i16`, `sfindloc1_i16`: runtime entry points exported from libgfortran.
- `gfc_array_i16`: source descriptor carrying rank, extents, strides, and base address for `GFC_INTEGER_16` data.
- `gfc_array_l1`: logical mask descriptor consumed by the masked variant after normalization to 1-byte logical access.
- Descriptor/runtime macros: `GFC_DESCRIPTOR_*`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `GFOR_POINTER_TO_L1`.

## Control Flow
The main function reduces one dimension of the input descriptor: it validates `DIM`, computes the length and stride for the searched axis, and constructs reduced-dimension stride metadata for the result traversal. It allocates the result descriptor when needed, then walks every non-reduced slice using `count[]` plus `sstride[]/dstride[]`. Each slice is searched either from the front or back, and the first matching 1-based position is stored as an `index_type`; no match yields `0`.

The masked form repeats the same slice traversal while advancing a mask cursor in parallel using byte strides and `GFOR_POINTER_TO_L1`. The scalar-mask form either delegates to `findloc1_i16` or zero-fills a correctly shaped result array if the scalar mask is false.

## Dependencies
Depends on `libgfortran.h` and `<assert.h>`, with build availability controlled by `HAVE_GFC_INTEGER_16`. It also depends on the generic descriptor/bounds-check infrastructure shared across libgfortran intrinsics.

## Integration Points
This specialization is selected by front-end lowering when the searched array element kind is `INTEGER(16)`. It integrates with the same intrinsic dispatch family as the other `findloc1_*` generated files and returns a reduced-rank index array to the caller.

## Risks
`INTEGER(16)` support is configuration dependent, so this code may be compiled out on targets without that kind. Because the search is exact-value based, any front-end canonicalization or conversion mismatch will produce a `0` result rather than a fuzzy match. Like the other generated specializations, descriptor shape correctness is enforced only at runtime.

## Test/Build Signals
The `#if defined (HAVE_GFC_INTEGER_16)` guard is the main build signal. The file exports three ABI-visible functions and includes explicit bounds-check branches for result-array validation when `compile_options.bounds_check` is active.
