# Research: sources/gcc/libgfortran/generated/cshift0_r8.c

## Purpose
Implements the scalar circular-shift helper for `REAL(8)` arrays.

## Important APIs/Data Structures
- Entry point `cshift0_r8`.
- Source/destination descriptor stride and extent metadata.
- `memcpy`-based contiguous section copying.

## Control Flow
The helper first determines whether contiguous data allows a blocked one-dimensional treatment of a higher-dimensional shift. It then computes the axis length, normalizes the scalar shift, and copies each section either with two wrapped block moves or by element-wise wrapped movement. Section advancement across outer dimensions is managed by a manual counter/carry loop.

## Dependencies
- Requires `HAVE_GFC_REAL_8`.
- Uses `libgfortran.h` and `<string.h>`.

## Integration Points
- Used under the generic `CSHIFT` runtime for scalar shifts on `REAL(8)` arrays.
- Matches the generated scalar-shift template shared with the other element kinds.

## Risks
- Contiguity assumptions in blocked mode are a correctness risk if descriptor semantics change.
- This low-level helper assumes prior caller validation of compatible array shapes.

## Test/Build Signals
- Compilation is gated by real kind-8 support.
- Tests should exercise negative shifts, large modulo-wrapped shifts, and strided array sections.
