# Research: sources/gcc/libgfortran/generated/cshift0_c16.c

## Purpose
Provides the scalar-shift `CSHIFT` helper for `COMPLEX(16)` arrays.

## Important APIs/Data Structures
- Entry point `cshift0_c16`.
- Source/destination descriptor strides and extents.
- `memcpy`-based fast path for contiguous sections.

## Control Flow
The function first decides whether a blocked contiguous optimization can treat part of the array as a flattened one-dimensional shift. It then computes the shifted-axis length and all outer section strides, normalizes the scalar shift with modulo arithmetic, and iterates over each section. Contiguous sections use two wrapped block copies; otherwise the code copies element by element from the shifted source start and then wraps to the section origin.

## Dependencies
- Requires `HAVE_GFC_COMPLEX_16`.
- Uses shared libgfortran descriptors and `<string.h>`.

## Integration Points
- Used beneath the generic `CSHIFT` runtime when the element kind is complex*16 and the shift is scalar.
- Mirrors the same control structure as other `cshift0_*` files, so template regeneration likely produced it.

## Risks
- Manual multidimensional advancement and blocked-mode flattening are both easy places for off-by-one defects.
- Performance depends heavily on whether descriptors are marked contiguous enough for the `memcpy` path.

## Test/Build Signals
- Compilation requires complex kind-16 support.
- Regression tests should include strided array sections, dimension values greater than one, and large negative shifts.
