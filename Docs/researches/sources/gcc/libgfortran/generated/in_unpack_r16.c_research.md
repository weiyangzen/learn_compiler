# Research: sources/gcc/libgfortran/generated/in_unpack_r16.c
## Purpose
This generated helper implements `internal_unpack_r16`, copying packed `REAL(16)` data back into a destination descriptor that may use arbitrary strides.

## Important APIs/data structures
The relevant types are `gfc_array_r16 *d` and `const GFC_REAL_16 *src`. Traversal state is kept in `index_type` arrays for counts, extents, and strides, with `dsize` used to detect dense layouts. The implementation depends on `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and `memcpy`.

## Control flow
The helper short-circuits when the source is null or exactly aliases the destination base address. It then scans the destination descriptor to compute whether a single `memcpy` can be used, returning early for empty dimensions. If the destination is not contiguous, it writes one element at a time through an odometer loop that advances `src` linearly and `dest` according to descriptor strides.

## Dependencies
The file includes `libgfortran.h` and `<string.h>`, and is compiled only when `HAVE_GFC_REAL_16` is defined. It depends on libgfortran descriptor metadata and standard C library copy support.

## Integration points
`internal_unpack_r16` is the inverse of the corresponding pack helper and is used after packed `REAL(16)` temporaries have been produced by other runtime code. It keeps destination-stride handling localized to one helper.

## Risks
The early alias check does not cover partial overlap. Empty extents become no-op returns. Because all placement logic trusts descriptor metadata, malformed strides or extents can silently corrupt output.

## Test/build signals
No direct tests are present in this file. Inclusion depends on `HAVE_GFC_REAL_16`, which is the main build-time signal for this specialization.
