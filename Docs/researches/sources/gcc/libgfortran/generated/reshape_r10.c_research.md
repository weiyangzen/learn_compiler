# Research: sources/gcc/libgfortran/generated/reshape_r10.c

## Purpose
Implements the `RESHAPE` intrinsic for `GFC_REAL_10` arrays. It reshapes extended-precision real data into a destination array descriptor, applying optional pad data when the source is too short.

## Important APIs/data structures
The file exports `reshape_r10` and operates on `gfc_array_r10` descriptors for the element arrays. It defines a one-dimensional `shape_type` for the `shape` and `order` arguments and uses `GFC_DESCRIPTOR_*` helpers, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `reshape_packed`, and bounds-check support.

## Control flow
The function derives the requested result rank and extents from `shape`, allocates the destination if needed, and exits early for empty shapes. When bounds checking is enabled it verifies destination extents, total source capacity, and that `ORDER` is a proper 1-based permutation; after that it either uses `reshape_packed` for contiguous arrays or manually advances result and source counters while switching to `PAD` after source exhaustion.

## Dependencies
Depends entirely on `libgfortran.h` and is conditionally compiled behind `HAVE_GFC_REAL_10`. Availability therefore tracks targets that support this real kind.

## Integration points
This is one generated kind-specific backend for Fortran `RESHAPE`, selected when the lowered operand type is real(kind=10). It integrates with the same descriptor ABI and shared helpers as the rest of the generated libgfortran intrinsic set.

## Risks
`REAL(10)` support varies by platform, so build presence is not universal. Runtime risks are the same as the sibling reshape files: illegal order vectors, extent mismatches, empty source-plus-pad combinations, and subtle bugs if noncontiguous stride metadata is wrong.

## Test/build signals
The code has the signature and structure expected from generated libgfortran sources. There are no in-file assertions beyond runtime checks, so evidence of correctness comes from successful guarded builds and Fortran intrinsic tests that reach extended-precision reshape cases.
