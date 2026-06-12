# Research: sources/gcc/libgfortran/generated/minloc1_16_i8.c

## Purpose
This generated source implements `MINLOC` along a specified dimension for `INTEGER(8)` arrays, returning `INTEGER(16)` element positions per output slice. Exported entry points are `minloc1_16_i8`, `mminloc1_16_i8`, and `sminloc1_16_i8`.

## Important APIs/data structures
- `gfc_array_i8` and `gfc_array_i16` descriptors carry source and result arrays.
- Per-slice traversal is controlled by `count[]`, `extent[]`, `sstride[]`, `dstride[]`, and optional mask byte strides `mstride[]`.
- Sentinel initialization uses `GFC_INTEGER_8_INFINITY` or `GFC_INTEGER_8_HUGE`.
- Mask arrays are normalized to `LOGICAL(1)` through `GFOR_POINTER_TO_L1`.

## Control flow
- `minloc1_16_i8` validates the selected dimension, computes the reduction-axis length and element stride, then derives a reduced-rank output shape omitting that axis.
- It lazily allocates destination storage and walks every slice with a manual multidimensional loop that rewinds base and destination pointers when a dimension is exhausted.
- Each slice scan records a 1-based minimum index, returns zero for empty reductions, and honors `back` for tie direction.
- `mminloc1_16_i8` adds masked slice scanning: it looks for the first true mask entry to initialize `minval` and leaves the result at zero when no true entries exist.
- `sminloc1_16_i8` implements scalar-mask short-circuit semantics by delegating or zero-filling depending on the scalar logical value.

## Dependencies
- `libgfortran.h` provides all descriptor, allocation, runtime error, and mask-conversion utilities used here.
- `<assert.h>` is included by the template.

## Integration points
- Supports compiler-lowered `MINLOC` operations on 64-bit integer data with 128-bit integer locations.
- Interoperates with arbitrary descriptor-based array sections, not just contiguous arrays.
- Shares a common generated shape with the `i1`, `i2`, `i4`, and `i16` siblings, differing only in source element width and sentinel macros.

## Risks
- Very large or negative descriptor strides rely entirely on caller/runtime descriptor correctness.
- Mask byte-stride handling is separate from data-element stride handling, so mismatched descriptor metadata can corrupt masked traversal.
- Since `INTEGER(16)` results are written regardless of source width, callers must supply a correctly typed destination descriptor or let the routine allocate it.

## Test/build signals
- Compile-time guard: `HAVE_GFC_INTEGER_8` and `HAVE_GFC_INTEGER_16`.
- Strong runtime signals include dimension validation failures, incorrect preallocated return shapes under bounds checking, and masked slices with no selected elements.
- Tie tests on repeated minima with `back=.false.` vs `.true.` are central to verifying the scan logic.
