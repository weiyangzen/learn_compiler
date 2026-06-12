# Research: sources/gcc/libgfortran/generated/in_unpack_r8.c
## Purpose
This generated helper provides `internal_unpack_r8`, scattering packed `REAL(8)` buffer contents back into a destination descriptor with arbitrary strides.

## Important APIs/data structures
The core types are `gfc_array_r8 *d` and `const GFC_REAL_8 *src`. Internal traversal uses `index_type` arrays for counters, extents, and strides plus `dsize` to detect contiguous destinations. The implementation depends on `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, and `memcpy`.

## Control flow
The function first handles no-op cases for null input and exact base-pointer aliasing. It then scans destination extents and strides, returning early for empty arrays and choosing `memcpy` when the layout is already contiguous. For strided destinations it falls back to an odometer-style scatter loop that copies one packed element at a time into each logical destination position.

## Dependencies
The file includes `libgfortran.h` and `<string.h>`, and is compiled only under `HAVE_GFC_REAL_8`. It relies on libgfortran descriptor metadata and libc bulk-copy behavior.

## Integration points
`internal_unpack_r8` is the inverse of `internal_pack_r8` and is used after packed-temporary processing of `REAL(8)` data. It isolates destination-stride logic from higher-level runtime code.

## Risks
The helper only recognizes exact aliasing as a no-copy case. Any incorrect stride or extent metadata will directly corrupt output placement. Empty extents result in a silent no-op, so callers must already encode the correct semantics for that case.

## Test/build signals
No tests are embedded locally. Build inclusion is controlled by `HAVE_GFC_REAL_8`, which is the main indicator that this specialization is active on the target.
