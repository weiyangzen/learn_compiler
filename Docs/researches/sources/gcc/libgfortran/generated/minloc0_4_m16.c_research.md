# Research: sources/gcc/libgfortran/generated/minloc0_4_m16.c

## Purpose
- This generated libgfortran specialization implements full-array `MINLOC` for `UNSIGNED(16)` inputs and returns one-based coordinates as `INTEGER(4)`.
- It exports `minloc0_4_m16`, `mminloc0_4_m16`, and `sminloc0_4_m16` for unmasked, array-masked, and scalar-masked execution.

## Important APIs/Data Structures
- `gfc_array_m16 *array` is the source descriptor over `GFC_UINTEGER_16` elements.
- `gfc_array_i4 *retarray` is a rank-1 descriptor sized to the source rank; it stores the selected location vector as `GFC_INTEGER_4`.
- `GFC_DESCRIPTOR_RANK/STRIDE/EXTENT` and `GFC_DIMENSION_SET` are the key descriptor APIs used to allocate and navigate the array.
- `count[]`, `extent[]`, `sstride[]`, and `mstride[]` provide the template’s explicit multidimensional traversal state.

## Control Flow
- The routines reject non-positive rank, lazily allocate `retarray`, and optionally run bounds/extent checks when runtime checking is enabled.
- Any non-positive extent produces an immediate all-zero result.
- `minloc0_4_m16` seeds `minval` from `GFC_UINTEGER_16_INFINITY` or `GFC_UINTEGER_16_HUGE`, initializes the destination to ones, and updates coordinates whenever a smaller element is found. `back` changes first-hit selection into last-hit selection on ties.
- `mminloc0_4_m16` converts the mask descriptor to `GFC_LOGICAL_1` addressing, starts with zeros, and only considers elements whose mask byte is true.
- `sminloc0_4_m16` avoids a full scan when the scalar mask is false by writing zeros directly.

## Dependencies
- `libgfortran.h` provides all descriptor macros, allocation/runtime helpers, mask conversion, and symbol export support.
- `<assert.h>` is template baggage rather than an active dependency in the function bodies.
- Build emission is guarded by `HAVE_GFC_UINTEGER_16 && HAVE_GFC_INTEGER_4`.

## Integration Points
- These symbols are the libgfortran landing point for lowered `MINLOC` calls over `UNSIGNED(16)` arrays when the result kind is `INTEGER(4)`.
- The descriptor allocation convention lets callers reuse or preallocate `retarray`, with optional runtime conformance checks.
- Because the file is generated from the same template as other `minloc0_*` units, family-wide bugs can surface here unchanged.

## Risks
- The masked numeric `back` loop shows the same visible `base` advance without a matching `mbase` advance inside the inner scan, which is a plausible mask-alignment defect.
- The code relies on exact descriptor metadata and stride math across arbitrary ranks; wrong extents or byte-stride assumptions would corrupt the returned coordinate vector.
- Support for `UNSIGNED(16)` depends on platform availability, so this specialization can be under-tested on common targets.

## Test/Build Signals
- `export_proto` exposes the three runtime entry points to the rest of libgfortran.
- Good tests should stress wide unsigned values, masked tie cases, empty arrays, and non-unit strides.
- The file has no local harness; successful coverage must come from libgfortran intrinsic and ABI tests on targets that actually define `GFC_UINTEGER_16`.
