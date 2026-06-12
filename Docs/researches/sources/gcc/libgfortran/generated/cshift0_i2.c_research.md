# Research: sources/gcc/libgfortran/generated/cshift0_i2.c

## Purpose
Implements scalar-shift circular movement for `INTEGER(2)` arrays as part of libgfortran `CSHIFT`.

## Important APIs/Data Structures
- Entry point `cshift0_i2`.
- Descriptor stride/extent arrays and block-copy helper usage.

## Control Flow
The function checks whether contiguous dimensions allow a flattened blocked algorithm, otherwise it records direct per-dimension strides. It reduces the scalar shift into the section length and then, for every section orthogonal to the chosen dimension, performs a wrapped copy either with two `memcpy` calls or with element-wise copying. The next section is selected through a manual carry loop over extents.

## Dependencies
- Compiled only with `HAVE_GFC_INTEGER_2`.
- Uses `libgfortran.h` and `<string.h>`.

## Integration Points
- One of the typed scalar-shift workers dispatched by higher-level `CSHIFT` code.
- Shares exact traversal strategy with sibling `cshift0_*` implementations.

## Risks
- The blocked path’s shift scaling by descriptor stride must match array layout exactly.
- Shape mismatches are assumed to have been handled by the caller.

## Test/Build Signals
- Build inclusion is gated by kind-2 integer support.
- Tests should verify shifts on leading and non-leading dimensions plus noncontiguous results.
