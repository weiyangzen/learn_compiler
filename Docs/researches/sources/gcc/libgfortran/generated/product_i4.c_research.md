# Research: sources/gcc/libgfortran/generated/product_i4.c

## Purpose
Implements generated libgfortran support for the `PRODUCT` intrinsic on unsigned 4-byte integer arrays, including unmasked, array-masked, and scalar-masked paths. It builds only when `HAVE_GFC_UINTEGER_4` is available.

## Important APIs/Data Structures
The exported entry points are `product_i4`, `mproduct_i4`, and `sproduct_i4`, operating on `gfc_array_m4` descriptors and logical masks. The implementation uses descriptor-derived extents, source strides, destination strides, mask byte strides, and a `GFC_UINTEGER_4` accumulator initialized to `1`.

## Control Flow
`product_i4` validates the dimension, derives the result rank as source rank minus one, lazily allocates the destination descriptor, and iterates over the remaining coordinates while multiplying along the reduced axis. `mproduct_i4` adds mask-kind normalization and synchronized source/mask traversal so only true mask elements contribute, while `sproduct_i4` delegates to the unmasked function for a true scalar mask and otherwise fills the result with identity values without touching the source data.

## Dependencies
This file depends on `libgfortran.h` for descriptor macros, `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `compile_options.bounds_check`. Generated conditionals around `HAVE_BACK_ARG` and optional logical-16 support also affect code shape.

## Integration Points
The helpers are part of the array intrinsic ABI used by compiler-lowered `PRODUCT` on unsigned 4-byte arrays. The distinct entry points match the front end's decision about whether `MASK` is absent, array-valued, or scalar.

## Risks
Arithmetic is modulo the element width, so overflow wraps silently. The nested carry logic over ranks and the separate mask-byte traversal must stay consistent with descriptor metadata; if a descriptor is malformed, failures may appear as silent miscomputations rather than immediate crashes.

## Test/Build Signals
The source includes runtime diagnostics for invalid dimensions, return-rank mismatches, unsupported logical sizes, and optional shape checks. No local tests are embedded, so correctness evidence must come from external libgfortran regression coverage.
