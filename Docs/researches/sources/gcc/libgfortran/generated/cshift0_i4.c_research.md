# Research: sources/gcc/libgfortran/generated/cshift0_i4.c

## Purpose
Implements the scalar `CSHIFT` helper for `INTEGER(4)` arrays.

## Important APIs/Data Structures
- Entry point `cshift0_i4`.
- Array descriptor strides/extents and `memcpy`-based contiguous copy path.

## Control Flow
The algorithm first decides whether a blocked contiguous shortcut applies. It then establishes the shifted-axis length, source/destination offsets, and section strides, normalizes the shift into range, and processes each section. Contiguous sections are copied by two block moves; strided sections are copied element by element with wraparound. Outer sections are traversed through the shared counter/carry loop.

## Dependencies
- Enabled by `HAVE_GFC_INTEGER_4`.
- Depends on `<string.h>` and runtime descriptor support.

## Integration Points
- Used internally for scalar-shift `CSHIFT` on integer(kind=4) arrays.
- Mirrors the generated helper structure shared with other kinds.

## Risks
- Manual section traversal is duplicated, so template drift across variants would be hard to spot.
- Modulo normalization around zero-length sections must remain consistent.

## Test/Build Signals
- Presence in the build requires kind-4 integer support.
- Good tests include large shifts, negative shifts, and descriptor layouts with non-unit strides.
