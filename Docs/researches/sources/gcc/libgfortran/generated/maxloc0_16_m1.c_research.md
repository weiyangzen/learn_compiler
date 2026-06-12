# Research: sources/gcc/libgfortran/generated/maxloc0_16_m1.c

## Purpose
This file implements `MAXLOC` for 1-byte unsigned integer arrays (`gfc_array_m1` / `GFC_UINTEGER_1`), returning a 16-byte integer coordinate vector. It provides unmasked, array-mask, and scalar-mask entry points.

## Important APIs/Data Structures
- `maxloc0_16_m1`, `mmaxloc0_16_m1`, `smaxloc0_16_m1`.
- `gfc_array_m1` source descriptors backed by `GFC_UINTEGER_1`.
- `gfc_array_i16` result descriptor and `gfc_array_l1` mask descriptor.
- Libgfortran descriptor helpers and mask normalization via `GFOR_POINTER_TO_L1`.

## Control Flow
- Allocates a rank-sized result descriptor when necessary and rejects rank-0 arrays.
- Records strides/extents for descriptor traversal and returns all zeros on empty extents.
- The unmasked scan initializes result coordinates to ones and seeds `maxval` to zero when no explicit infinity macro exists, which is the minimum representable unsigned value.
- It then walks the array using the common counter-based traversal, updating indices on `>` or `>=` depending on `back`.
- The masked form delegates for `mask == NULL`, otherwise zeros the result until it encounters the first selected candidate and then continues comparison only for true mask elements.
- The scalar-mask form either forwards to the unmasked routine or returns zeros.

## Dependencies
- `libgfortran.h`, `<assert.h>`, runtime error helpers, allocation helpers, and bounds-check helpers.

## Integration Points
- Used by compiler-generated `MAXLOC` calls for unsigned 1-byte source arrays with a wide integer result.
- Shares almost all logic with the other `m*` unsigned generated variants.

## Risks
- Unsigned specializations use zero as the fallback minimum, so zero-filled arrays depend on `back` to distinguish first-vs-last ties.
- Bounds and mask conformance checks are runtime-optional.
- The generated template still contains optional `*_QUIET_NAN` scaffolding, which is unusual for integer-like kinds and reflects shared generation rather than a handwritten design.
- Unsupported logical mask storage widths abort at runtime.

## Test/Build Signals
- Build-gated by `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_16`.
- No embedded tests; expected coverage comes from libgfortran `MAXLOC` regression tests for unsigned kinds, masking, and `back` behavior.
