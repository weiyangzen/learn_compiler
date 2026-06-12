# Research: sources/gcc/libgfortran/generated/cshift0_c4.c

## Purpose
Implements the scalar-shift `CSHIFT` helper for `COMPLEX(4)` arrays.

## Important APIs/Data Structures
- Entry point `cshift0_c4`.
- Rank/extent/stride descriptor metadata for source and destination arrays.
- `memcpy` for contiguous wrapped moves.

## Control Flow
The function determines whether it can flatten contiguous dimensions into a blocked shift, otherwise it computes per-dimension stride metadata directly. After normalizing the shift into range, it processes each section of the array along the chosen dimension. Contiguous sections are copied in two blocks, while strided sections use element-wise copies from the shifted start and then wrap to the front.

## Dependencies
- Enabled by `HAVE_GFC_COMPLEX_4`.
- Uses common libgfortran descriptor helpers and `<string.h>`.

## Integration Points
- Invoked by `CSHIFT` support code for scalar shifts on `COMPLEX(4)` arrays.
- Shares behavior with the other scalar-shift generated helpers.

## Risks
- Wrong contiguity detection could make the blocked transformation invalid.
- Manual carry logic across dimensions is duplicated and must stay synchronized with sibling files.

## Test/Build Signals
- Compilation requires complex kind-4 support.
- Useful tests include shifting along different dimensions, negative shifts, and non-unit descriptor strides.
