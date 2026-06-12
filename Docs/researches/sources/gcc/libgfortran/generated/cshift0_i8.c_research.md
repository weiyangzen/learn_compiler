# Research: sources/gcc/libgfortran/generated/cshift0_i8.c

## Purpose
Implements scalar circular shifting for `INTEGER(8)` arrays as a low-level `CSHIFT` helper.

## Important APIs/Data Structures
- Entry point `cshift0_i8`.
- Descriptor-based source/destination stride and extent metadata.
- `memcpy` fast path for contiguous sections.

## Control Flow
The function determines whether it can flatten contiguous dimensions into a blocked one-dimensional shift. It computes the effective axis length and all outer traversal strides, brings the scalar shift into the valid wrapped range, and then copies each section. Two-block `memcpy` is used for contiguous data; otherwise the code performs wrapped element-by-element movement before advancing to the next section.

## Dependencies
- Requires `HAVE_GFC_INTEGER_8`.
- Uses common descriptor helpers and `<string.h>`.

## Integration Points
- Supports scalar `CSHIFT` for integer*8 arrays underneath higher-level runtime dispatch.
- Shares the generated algorithm skeleton used for other scalar-shift types.

## Risks
- Wrong blocked-mode contiguity detection would shift flattened memory incorrectly.
- Caller-side descriptor shape validation is assumed rather than repeated here.

## Test/Build Signals
- Build presence is controlled by kind-8 integer support.
- Regression tests should cover contiguous and strided arrays, multiple dimensions, and oversize shifts.
