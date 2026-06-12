# Research: sources/gcc/libgfortran/generated/reshape_c17.c

## Purpose
Implements the generated libgfortran helper for the `RESHAPE` intrinsic on `COMPLEX(17)` arrays. It handles descriptor-based source, target shape, optional pad data, and optional order permutation and is only built when `HAVE_GFC_COMPLEX_17` is available.

## Important APIs/Data Structures
The public entry point is `reshape_c17`, with `shape_type` defined via `GFC_FULL_ARRAY_DESCRIPTOR(1, index_type)`. The routine stores separate traversal metadata for result, source, and pad arrays, including counts, extents, strides, current pointers, and packed-size hints used to decide whether `reshape_packed` can be used.

## Control Flow
The function validates the relationship between the shape descriptor and the return descriptor, allocates the destination if its storage is absent, and optionally checks source size and order validity under bounds checking. When result, source, and pad are all packed it delegates to `reshape_packed`; otherwise it iterates element-by-element, advancing destination coordinates independently and switching from source to pad cycling once source elements are exhausted.

## Dependencies
It relies on `libgfortran.h` for descriptor access, allocation, assertions, runtime errors, bounds-check options, and the external packed reshape helper. The code assumes all participating descriptors follow libgfortran's normal rank/extent/stride conventions.

## Integration Points
This file integrates directly with compiler-lowered `RESHAPE` calls for `COMPLEX(17)` arrays within libgfortran's intrinsic runtime. The optional `ORDER` argument is interpreted as a permutation descriptor, and the packed helper provides a shared fast path for contiguous layouts.

## Risks
The iterator that manages source exhaustion, pad fallback, and destination carry propagation is complicated and sensitive to off-by-one errors. Incorrect descriptor metadata or an invalid `ORDER` permutation can lead to runtime errors, and the explicit `abort()` on simultaneously empty source and pad highlights that some invalid states are treated as impossible rather than recoverable.

## Test/Build Signals
The file includes runtime diagnostics for bad return rank, insufficient source size without pad support, invalid or duplicate order values, and optional destination extent mismatches. There are no local unit tests or assertions beyond `GFC_ASSERT` on nonzero ranks.
