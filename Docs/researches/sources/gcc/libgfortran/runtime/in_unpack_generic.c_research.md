# Research: sources/gcc/libgfortran/runtime/in_unpack_generic.c

## Purpose
Restores data from packed temporaries into general array descriptors, choosing specialized unpack loops for common scalar kinds and a generic memcpy traversal otherwise.

## Important APIs/data structures
- `internal_unpack(gfc_array_char *d, const void *s)`: exported entry point.
- Type dispatch mirrors `internal_pack`, using `GFC_DTYPE_TYPE_SIZE(d)` and fallback `GFC_DESCRIPTOR_SIZE(d)`.
- Specialized helpers include `internal_unpack_1`, `internal_unpack_r8`, `internal_unpack_c8`, and optional wider-kind variants.
- Generic traversal uses descriptor rank/extents/strides plus element byte size.

## Control flow
- If source and destination addresses match or the source is null, the function returns immediately.
- It then attempts kind-based specialized unpack dispatch, followed by size/alignment-based dispatch.
- The generic path computes whether the destination is contiguous; if so it performs one `memcpy` over the full element count.
- Otherwise it walks the destination descriptor with a multidimensional counter and copies one element at a time from the linear packed source.

## Dependencies
- Includes `libgfortran.h` and `<string.h>`.
- Depends on the generated or platform-specific specialized unpack helpers.

## Integration points
- Counterpart to `internal_pack` for copy-back of temporary arrays after procedure calls or intrinsic evaluation.
- Used only for plain byte-copy-compatible element types; class and deep-copy cases are handled elsewhere.

## Risks
- Like the pack side, descriptor type metadata may be insufficient to distinguish some wide real/complex kinds, leading to generic fallback and performance penalties.
- The function does not free the source temporary; ownership is external, unlike the class-specific unpack helper.
- Alignment checks are critical for strict-alignment targets; removing them would be unsafe.

## Test/build signals
- Relevant tests overlap with packing coverage: slices, strides, aligned/unaligned buffers, optional wide kinds, and already-aliased source/destination cases.
- The presence of architecture-dependent alignment macros indicates portability-sensitive behavior.
- FIXME comments again mark this as sensitive to future descriptor redesign.
