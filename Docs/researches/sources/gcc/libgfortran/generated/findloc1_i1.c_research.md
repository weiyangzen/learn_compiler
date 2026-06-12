# Research: sources/gcc/libgfortran/generated/findloc1_i1.c

## Purpose
Implements the rank-reducing `FINDLOC` runtime entry points for `INTEGER(1)` arrays. The file handles plain search, array-mask search, and scalar-mask search when Fortran lowers `FINDLOC(array, value, dim=..., mask=..., back=...)` for this element kind.

## Important APIs/Data Structures
- `findloc1_i1`, `mfindloc1_i1`, `sfindloc1_i1`: exported entry points for unmasked, array-masked, and scalar-masked execution.
- `gfc_array_i1`, `gfc_array_l1`, `gfc_array_index_type`: libgfortran descriptors for source arrays, logical masks, and the index result array.
- Descriptor helpers from `libgfortran.h`: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`.
- Runtime helpers: `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `GFOR_POINTER_TO_L1`.

## Control Flow
The core routine converts the 1-based `DIM` argument to zero-based indexing, validates it, and extracts the target-dimension extent and stride. It then builds reduced-rank stride and extent tables by skipping the reduced dimension, allocates or validates the destination descriptor, and iterates over every slice with an odometer-style counter. For each slice it scans forward or backward depending on `back`, returns the first 1-based position where `*src == value`, and stores `0` if no match is found.

`mfindloc1_i1` adds mask normalization through `GFOR_POINTER_TO_L1`, uses byte strides for the mask, and only accepts elements where both `*msrc` and `*src == value` hold. `sfindloc1_i1` delegates to the unmasked path when the scalar mask is absent or true; otherwise it still allocates and shapes the reduced result array, then fills every result element with `0`.

## Dependencies
This file depends on `libgfortran.h` for descriptor definitions, allocation helpers, error paths, and bounds-check hooks, plus `<assert.h>` for template-level assertions. It assumes `HAVE_GFC_INTEGER_1` is enabled and that logical masks can be normalized to `GFC_LOGICAL_1`.

## Integration Points
The exported symbols are part of libgfortran's intrinsic runtime ABI. Front-end generated code can call the unmasked form directly or choose the masked/scalar-mask variants based on the original Fortran call shape. The return value is an array of indices whose rank is one less than the source array rank.

## Risks
Generated stride arithmetic is correct only if descriptors are well-formed; malformed extents or mismatched ranks fail at runtime rather than compile time. The code compares integers by raw equality only, so any caller-side type conversion issues surface here as missed matches. The scalar-mask false path is easy to overlook because it does not simply early-return; it must still produce a correctly shaped zero-filled result.

## Test/Build Signals
Compilation is gated by `#if defined (HAVE_GFC_INTEGER_1)`. The use of `export_proto(...)` marks these symbols as externally visible runtime entry points, and the optional `compile_options.bounds_check` path adds runtime validation coverage for return-array shape checks.
