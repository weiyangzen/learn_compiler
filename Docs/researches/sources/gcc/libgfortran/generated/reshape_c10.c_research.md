# Research: sources/gcc/libgfortran/generated/reshape_c10.c

## Purpose
Implements the generated libgfortran runtime helper for the `RESHAPE` intrinsic on `COMPLEX(10)` arrays. It handles a source array, a rank-1 shape descriptor, an optional pad array, and an optional order descriptor, and is compiled only when `HAVE_GFC_COMPLEX_10` is available.

## Important APIs/Data Structures
The exported entry point is `reshape_c10`, with `shape_type` defined as a one-dimensional full array descriptor of `index_type`. The implementation maintains separate extent, stride, count, and pointer sets for return (`r*`), source (`s*`), and pad (`p*`) traversal, and it may call the bulk helper `reshape_packed` when all three arrays are contiguous.

## Control Flow
The function validates that the rank implied by `shape` matches the return descriptor, normalizes nonpositive shape entries to zero, and allocates the destination if needed. It then optionally validates bounds, source size, and `ORDER` uniqueness, tries a packed fast path for contiguous storage, and otherwise performs an element-by-element copy that exhausts the source first and then cycles through the pad array as required until the destination shape is filled.

## Dependencies
The file depends heavily on `libgfortran.h` for descriptor access macros, `GFC_FULL_ARRAY_DESCRIPTOR`, `GFC_ASSERT`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `compile_options.bounds_check`, and the external `reshape_packed` helper. It also depends on descriptor conventions for extents, strides, and rank metadata across source, pad, order, and return arrays.

## Integration Points
This source is part of libgfortran's array intrinsic runtime and is invoked by compiler lowering of `RESHAPE` for `COMPLEX(10)` elements. The optional `PAD` and `ORDER` descriptors are passed in the exact descriptor format used throughout the runtime, and the packed fast path reuses a shared byte-oriented helper rather than duplicating contiguous copy logic.

## Risks
The manual multidimensional iterator is complex and sensitive to rank, extent, and stride correctness across four descriptors. If both source and pad are empty the function calls `abort()`, reflecting an invalid state that earlier checks are expected to prevent; subtle bugs in `ORDER` or descriptor shape handling could therefore lead to hard failures or misordered results.

## Test/Build Signals
The file contains runtime checks for return-rank mismatch, invalid source size when pad data is unavailable, out-of-range or duplicate `ORDER` entries, and optional destination extent mismatches under bounds checking. There are no local tests, so validation must come from broader libgfortran intrinsic coverage for `RESHAPE`.
