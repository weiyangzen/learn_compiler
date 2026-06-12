# Research: sources/gcc/libgfortran/generated/findloc1_r17.c

## Purpose
Implements the `FINDLOC` DIM-reduction path for `REAL(17)` arrays. It is another generated floating-point specialization, handling plain, masked, and scalar-mask calls.

## Important APIs/Data Structures
- `findloc1_r17`, `mfindloc1_r17`, `sfindloc1_r17`.
- `gfc_array_r17` for source data, `gfc_array_l1` for masks, and `gfc_array_index_type` for the result array.
- Shared descriptor macros, allocation, and bounds-check helpers from `libgfortran.h`.

## Control Flow
The algorithm is the same family pattern used throughout `findloc1_*`: validate `DIM`, determine the searched-axis length and stride, compute reduced-rank extents for all other axes, allocate/validate the result descriptor, and iterate through each orthogonal slice. Each slice is searched linearly using exact `REAL(17)` equality, optionally reversed by `back`, and the first matching position is stored as a 1-based index. Absent matches yield `0`.

The masked form adds a parallel logical-mask walk with byte strides and uses only masked-in elements. The scalar-mask form either delegates to the unmasked routine or creates a same-shaped all-zero result when the scalar mask is false.

## Dependencies
Depends on `libgfortran.h`, `<assert.h>`, and the availability guard `HAVE_GFC_REAL_17`. It assumes the surrounding runtime provides descriptor metadata and logical-mask normalization services.

## Integration Points
This specialization would be selected only on configurations where `REAL(17)` exists and front-end lowering emits the matching entry point. It participates in the same libgfortran intrinsic ABI family as the `REAL(4/8/10/16)` and integer versions.

## Risks
`REAL(17)` is highly target-specific, so portability is the main build concern. At runtime, exact floating-point equality can cause surprising `0` results. As a generated file, it also inherits the family-wide risk that template bugs propagate unchanged to every supported kind.

## Test/Build Signals
The file is guarded by `#if defined (HAVE_GFC_REAL_17)`. Exported symbol declarations and optional bounds-check code are the clearest signals that the implementation is part of the public intrinsic runtime surface.
