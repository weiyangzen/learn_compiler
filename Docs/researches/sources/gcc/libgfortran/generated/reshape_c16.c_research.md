# Research: sources/gcc/libgfortran/generated/reshape_c16.c

## Purpose
Implements the generated libgfortran runtime helper for `RESHAPE` on `COMPLEX(16)` arrays. The helper accepts source, shape, optional pad, and optional order descriptors and is compiled only when `HAVE_GFC_COMPLEX_16` is defined.

## Important APIs/Data Structures
The exported symbol is `reshape_c16`, and `shape_type` is a rank-1 full descriptor over `index_type`. The code keeps parallel traversal state for the destination, source, and pad descriptors through arrays of counts, extents, and strides, and it can hand contiguous work to `reshape_packed`.

## Control Flow
The function reads the target rank from the shape descriptor, normalizes nonpositive shape entries, and allocates the return array if necessary. After optional bounds and order validation, it either invokes `reshape_packed` for fully packed layouts or enters a fallback iterator that copies elements from source until exhausted, then switches to cycling through pad data until every destination coordinate is written.

## Dependencies
The implementation depends on `libgfortran.h` for descriptor macros, assertions, allocation, runtime diagnostics, and the declaration of `reshape_packed`. It also relies on the common libgfortran descriptor contract for rank, stride, extent, and base-address management.

## Integration Points
This helper is one kind-specialized endpoint in libgfortran's `RESHAPE` intrinsic runtime and is called directly from compiler-lowered code for `COMPLEX(16)` arrays. The packed fast path integrates with a shared byte-copy helper, while the fallback path stays entirely descriptor-driven.

## Risks
The fallback iterator has a large state surface and is easy to break if generator logic or descriptor invariants change. Behavior when shape entries are nonpositive silently collapses those extents to zero, and invalid states with no source and no pad ultimately reach `abort()`, so upstream validation remains important.

## Test/Build Signals
The file emits runtime errors for rank mismatches, insufficient source size when no pad can supply the remainder, invalid `ORDER` permutations, and bounds-check extent mismatches. It contains no file-local tests.
