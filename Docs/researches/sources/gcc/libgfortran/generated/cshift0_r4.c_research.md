# Research: sources/gcc/libgfortran/generated/cshift0_r4.c

## Purpose
Implements the scalar `SHIFT` helper for `CSHIFT` on `REAL(4)` arrays.

## Important APIs/Data Structures
- Entry point `cshift0_r4`.
- Descriptor metadata for source/destination arrays and `memcpy` for contiguous sections.

## Control Flow
The function tests for a flattened blocked path on contiguous arrays, otherwise it records the shifted-axis offset and outer section strides directly. It reduces the scalar shift into range and copies each section by either two contiguous block moves or an element-wise wrapped loop. The traversal across the rest of the dimensions uses a manual carry mechanism based on extents.

## Dependencies
- Compiled under `HAVE_GFC_REAL_4`.
- Uses libgfortran descriptor macros and `<string.h>`.

## Integration Points
- Typed backend for scalar `CSHIFT` on `REAL(4)` arrays.
- Shares code shape with every other `cshift0_*` helper.

## Risks
- Wrong shape assumptions from the caller can produce bad writes because this helper does not redo bounds checks.
- Flattened blocked mode must remain exactly aligned with descriptor stride semantics.

## Test/Build Signals
- Build presence depends on real kind-4 support.
- Tests should cover block-copy and element-copy paths, plus different shift magnitudes and dimensions.
