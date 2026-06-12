# Research: sources/gcc/libgfortran/generated/cshift0_r17.c

## Purpose
Implements scalar circular shifts for `REAL(17)` arrays as part of the `CSHIFT` runtime support.

## Important APIs/Data Structures
- Entry point `cshift0_r17`.
- Descriptor stride/extent arrays and `memcpy`-based fast path.

## Control Flow
The function mirrors the shared scalar-shift template: decide whether contiguous blocked mode is available, compute the effective shifted-axis length and section strides, normalize the scalar shift, and then copy each section with either two contiguous blocks or wrapped element-wise movement. The next section is reached using a manual multidimensional carry loop.

## Dependencies
- Enabled only under `HAVE_GFC_REAL_17`.
- Uses runtime descriptor helpers and `<string.h>`.

## Integration Points
- Supports scalar `CSHIFT` for the nonstandard real kind 17.
- Tied to the same kind-17 configuration path that controls other generated real-17 sources.

## Risks
- Target-specific kind-17 support makes this code more likely to encounter ABI or availability issues.
- Any bug in the generic generated template propagates directly here.

## Test/Build Signals
- Successful compilation is the primary build signal that kind-17 real support is wired correctly.
- Runtime tests should stress wraparound semantics and noncontiguous arrays.
