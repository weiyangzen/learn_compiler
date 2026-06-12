# Research: sources/gcc/libgfortran/generated/in_pack_c17.c
## Purpose
This generated helper provides `internal_pack_c17`, which materializes a contiguous `COMPLEX(17)` buffer from a possibly strided libgfortran array descriptor.

## Important APIs/data structures
The descriptor type is `gfc_array_c17` and the element type is `GFC_COMPLEX_17`. State for traversal is held in `index_type count[]`, `extent[]`, `stride[]`, `stride0`, and `ssize`. Descriptor inspection uses `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DESCRIPTOR_EXTENT`, while allocation uses `xmallocarray`.

## Control flow
The function first decides whether packing is needed by comparing each dimension’s actual stride to the expected contiguous stride product. If extents are empty or the descriptor is already contiguous, it returns `source->base_addr`. Otherwise it allocates `ssize` elements and copies them one by one into the destination buffer using a generic multidimensional counter loop that advances through the logical array order independent of the physical source layout.

## Dependencies
The file includes `libgfortran.h` and only participates in builds where `HAVE_GFC_COMPLEX_17` is defined. All structural assumptions come from libgfortran’s descriptor macros.

## Integration points
This helper supports runtime operations that need packed `COMPLEX(17)` storage without changing the original descriptor. Its behavior matches the broader `internal_pack_*` family, so callers can treat it as the kind-specific implementation for this element width.

## Risks
The function returns either borrowed or newly allocated storage, so caller ownership discipline matters. The TODO note about removed stride-zero temporary detection means the packed heuristic is intentionally narrow. If descriptor metadata is corrupt, the odometer traversal can mis-copy elements without any local validation.

## Test/build signals
No standalone tests live here. The build signal is the `HAVE_GFC_COMPLEX_17` guard, and successful integration depends on the matching descriptor and complex type definitions existing in the runtime headers.
