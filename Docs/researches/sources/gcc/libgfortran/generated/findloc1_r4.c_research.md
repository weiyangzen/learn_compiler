# Research: sources/gcc/libgfortran/generated/findloc1_r4.c

## Purpose
Supplies the `REAL(4)` version of rank-reducing `FINDLOC`. The routine searches along a specified dimension and returns a reduced-rank array containing 1-based match positions.

## Important APIs/Data Structures
- `findloc1_r4`, `mfindloc1_r4`, `sfindloc1_r4`.
- `gfc_array_r4` source descriptor and `gfc_array_index_type` destination descriptor.
- `gfc_array_l1` logical-array mask descriptor.
- `libgfortran.h` descriptor macros and helpers such as `runtime_error`, `xmallocarray`, and `bounds_ifunction_return`.

## Control Flow
The file validates the user-supplied dimension, converts it to zero-based indexing, and computes the stride and extent of the searched axis. It then collapses the remaining axes into reduced-rank metadata, allocates or checks the return descriptor, and loops over each slice with an odometer-style `count[]`. Within each slice it compares `*src == value`, scanning forward or backward according to `back`, and stores a 1-based position or `0`.

`mfindloc1_r4` adds logical-array masking by maintaining both data and mask cursors and normalizing the mask representation to `GFC_LOGICAL_1`. `sfindloc1_r4` either reuses the plain search or zero-fills a correctly shaped result if the scalar mask disables all matches.

## Dependencies
Requires `libgfortran.h`, `<assert.h>`, and `HAVE_GFC_REAL_4`. The implementation relies entirely on the generic descriptor and runtime helper layer.

## Integration Points
This is the common single-precision runtime entry point family that lowered Fortran code will target for `FINDLOC(..., DIM=...)` over `REAL(4)` arrays. It integrates tightly with libgfortran descriptor semantics and the shared logical-mask ABI.

## Risks
The most visible semantic risk is exact floating-point equality: values that are mathematically equal but rounded differently will not match. The code also assumes destination descriptors are either null-base and allocatable or already correctly shaped; otherwise it traps via runtime checks.

## Test/Build Signals
The `HAVE_GFC_REAL_4` guard controls compilation. The file exports its entry points through `export_proto`, and optional bounds-checking adds runtime verification of return-array extents.
