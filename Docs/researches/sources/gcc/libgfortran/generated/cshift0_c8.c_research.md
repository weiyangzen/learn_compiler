# Research: sources/gcc/libgfortran/generated/cshift0_c8.c

## Purpose
Implements the scalar `SHIFT` helper for `CSHIFT` on `COMPLEX(8)` arrays.

## Important APIs/Data Structures
- Entry point `cshift0_c8`.
- Descriptor stride and extent arrays used to walk sections.
- `memcpy`-based block-move optimization for contiguous elements.

## Control Flow
The function optionally enters a blocked path for contiguous arrays when shifting a non-leading dimension, collapsing earlier dimensions into the effective axis length. Otherwise it records the chosen-dimension stride and the outer section strides directly from descriptors. It bounds the shift into the section length and then copies each section either via two contiguous blocks or by wrapped element-wise movement. Section iteration uses a manual count-and-carry loop.

## Dependencies
- Compiled under `HAVE_GFC_COMPLEX_8`.
- Uses `libgfortran.h` descriptor helpers and `<string.h>`.

## Integration Points
- Acts as a typed worker beneath generic `CSHIFT` runtime entry points for scalar shifts.
- Matches the generated scalar-shift template used across other complex, integer, and real kinds.

## Risks
- Flattened blocked mode assumes contiguity in both source and destination descriptors.
- Incorrect modulo normalization would break negative or oversized shifts.

## Test/Build Signals
- Build presence requires complex kind-8 support.
- Runtime tests should exercise blocked mode, strided mode, and dimension selection.
