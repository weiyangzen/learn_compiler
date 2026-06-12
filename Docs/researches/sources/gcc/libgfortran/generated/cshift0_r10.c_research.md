# Research: sources/gcc/libgfortran/generated/cshift0_r10.c

## Purpose
Implements the scalar-shift `CSHIFT` helper for `REAL(10)` arrays.

## Important APIs/Data Structures
- Entry point `cshift0_r10`.
- Descriptor strides/extents, plus `memcpy` optimization for contiguous paths.

## Control Flow
The function checks for a contiguous blocked opportunity, otherwise records direct per-dimension strides and the target axis length. It reduces the scalar shift into range, then for each orthogonal section either uses two wrapped block copies or an element-wise wrapped copy loop. A manual counter updates the current section pointers until all sections are processed.

## Dependencies
- Compiled under `HAVE_GFC_REAL_10`.
- Uses `libgfortran.h` descriptors and `<string.h>`.

## Integration Points
- Typed backend for scalar `SHIFT` calls to `CSHIFT` on `REAL(10)` arrays.
- Generated in parallel with integer and complex helpers for the same intrinsic.

## Risks
- Extended-precision element size can make alignment and ABI issues more visible on some targets.
- The algorithm relies on caller-provided descriptors already matching in shape.

## Test/Build Signals
- Build inclusion requires real kind-10 support.
- Tests should cover negative shifts, non-leading dimensions, and noncontiguous descriptors.
