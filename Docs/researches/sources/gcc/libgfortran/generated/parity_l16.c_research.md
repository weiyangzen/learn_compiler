# Research: sources/gcc/libgfortran/generated/parity_l16.c

## Purpose
`parity_l16` is the generated libgfortran reduction helper for the Fortran `PARITY` intrinsic over `LOGICAL(16)` arrays. It reduces one dimension of a logical descriptor and returns the exclusive-or of each slice, producing a result with rank one lower than the input.

## Important APIs/Data Structures
- `parity_l16(gfc_array_l16 *retarray, gfc_array_l16 *array, const index_type *pdim)` is the exported symbol for this kind.
- `gfc_array_l16`, `GFC_LOGICAL_16`, and `index_type` provide the descriptor and scalar types used by the reduction loop.
- `count`, `extent`, `sstride`, and `dstride` are the generic libgfortran cursor arrays that track the surviving output dimensions.
- `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, and `compile_options.bounds_check` handle descriptor manipulation and runtime checking.
- The reduction state is a single `GFC_LOGICAL_16` accumulator updated with `result = result != *src`, which encodes logical parity without branching.

## Control Flow
The routine converts `DIM` from Fortran's 1-based numbering to a zero-based index and rejects illegal dimensions before any traversal starts. It then removes the reduced dimension from the output-shape tables, allocates `retarray` when needed, or validates an already-allocated result descriptor when bounds checking is enabled. The main loop iterates over every destination slice, walks `len` elements along the source stride `delta`, toggles the logical accumulator for each true source element, stores the final parity value, and finally advances both descriptors through the same multidimensional counter logic used by other generated reductions.

## Dependencies
This file depends on `libgfortran.h` for descriptor accessors, allocation helpers, diagnostic routines, and the global bounds-check flag. It has no external math-library dependency, but it does rely on the exact runtime representation of `LOGICAL(16)` values so that the `!=` toggle preserves Fortran logical semantics for this kind.

## Integration Points
The compiler lowers descriptor-based `LOGICAL(16)` `PARITY` reductions to `parity_l16` when the result must be computed at runtime. Because the shape-elision and allocation protocol matches other libgfortran transformational intrinsics, this file plugs into the same descriptor ABI as `NORM2`, `SUM`, and related rank-reducing helpers.

## Risks
Empty reductions return logical false because the accumulator starts at zero and the loop never flips it, which is correct for parity but can hide shape problems in callers that accidentally pass zero extents. The loop trusts descriptor strides and extents completely, so malformed descriptors can still step outside the intended storage. There is also no short-circuit path, so even slices whose parity is already known continue to traverse the full reduced dimension.

## Test/Build Signals
The specialization is gated by `HAVE_GFC_LOGICAL_16` for both the descriptor and scalar kind. Bounds-check runs cover the return-descriptor validation path, while runtime dimension mistakes surface through the explicit `runtime_error` strings for bad `DIM` values and rank mismatches.
