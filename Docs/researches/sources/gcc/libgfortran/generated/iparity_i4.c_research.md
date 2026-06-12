# Research: sources/gcc/libgfortran/generated/iparity_i4.c
## Purpose
This generated runtime file implements the Fortran `IPARITY` reduction for `INTEGER(4)` arrays. It provides unmasked (`iparity_i4`), array-masked (`miparity_i4`), and scalar-masked (`siparity_i4`) entry points.

## Important APIs/data structures
The core descriptors are `gfc_array_i4` for source/result arrays and `gfc_array_l1` for array masks. The implementation uses `index_type` arrays for counts, extents, source strides, destination strides, and mask strides, with descriptor metadata accessed via `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET`. Runtime support comes from `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, and `GFOR_POINTER_TO_L1`.

## Control flow
`iparity_i4` converts the 1-based `DIM` to zero-based form, validates it, computes the reduction-axis span, and constructs the lowered-rank result descriptor by removing that axis. It allocates `retarray` if necessary or validates a preexisting result, then traverses every non-reduced coordinate with an odometer loop and XOR-reduces the source slice along the removed dimension, writing zero for empty reductions. `miparity_i4` performs the same traversal but normalizes mask storage to logical bytes and only folds in elements whose mask entry is true. `siparity_i4` reuses the unmasked path when the scalar mask is null or true; when false, it allocates or validates the reduced result and fills it entirely with zeros.

## Dependencies
The file includes `libgfortran.h` and is compiled only when `HAVE_GFC_INTEGER_4` is defined, even though the preprocessor guard repeats the same macro twice. Masked forms also use `HAVE_BACK_ARG` and optionally `HAVE_GFC_LOGICAL_16`.

## Integration points
This file is part of libgfortran’s intrinsic-runtime support for frontend-lowered `IPARITY` calls on 4-byte integers. It integrates with descriptor-based ABI conventions, runtime allocation, and bounds-check diagnostics.

## Risks
Incorrect dimensions, incompatible result shapes, or mask extent mismatches produce runtime errors. Mask interpretation depends on size-based conversion to `GFC_LOGICAL_1`, so invalid mask descriptors can cause silent parity errors. The scalar-false branch intentionally skips all source reads and returns a zero-filled result, which is semantically correct but non-obvious when tracing execution.

## Test/build signals
There are no file-local tests. Build visibility depends on `HAVE_GFC_INTEGER_4`, and runtime error messages explicitly mention `IPARITY`, making bad descriptor or argument cases observable.
