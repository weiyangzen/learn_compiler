# Research: sources/gcc/libgfortran/generated/minval_m4.c

## Purpose
Implements dimension-reducing `MINVAL` for the generated `m4` specialization with `gfc_array_m4` descriptors. The exported runtime symbols are `minval_m4`, `mminval_m4`, and `sminval_m4`.

## Important APIs/data structures
The file uses `gfc_array_m4` for source and result arrays, `gfc_array_l1` for masks, descriptor helpers for rank/extent/stride math, `GFC_DIMENSION_SET` and `xmallocarray` for result allocation, and optional bounds-check helpers. Type sentinels are `GFC_UINTEGER_4_HUGE`, optional `GFC_UINTEGER_4_INFINITY`, and optional `GFC_UINTEGER_4_QUIET_NAN`.

## Control flow
`minval_m4` checks the requested dimension, computes the reduced-rank shape, allocates or validates the result descriptor, and performs one reduced-dimension scan per output element. Empty reduced extents yield `GFC_UINTEGER_4_HUGE`; otherwise the code tracks the minimum value across the slice. Under quiet-NaN builds, a seed-search prepass may produce `GFC_UINTEGER_4_QUIET_NAN` when no comparable value is found. `mminval_m4` uses the same scan with an array mask and returns `HUGE` when the mask selects nothing. `sminval_m4` either delegates or fills the result with `GFC_UINTEGER_4_HUGE`.

## Dependencies
Includes `libgfortran.h` and is guarded by `HAVE_GFC_UINTEGER_4 && HAVE_GFC_UINTEGER_4`.

## Integration points
These symbols integrate with the generic libgfortran descriptor runtime and implement lowered `MINVAL(..., dim=..., mask=...)` calls for the `m4` specialization.

## Risks
The dormant `HAVE_BACK_ARG` branch appears broken because it forwards an undeclared `back` parameter. Corner-case results depend on optional infinity and quiet-NaN support. Non-contiguous source sections stress the descriptor stride rewrite logic.

## Test/build signals
The implementation includes dimension validation, dynamic allocation, optional shape checks, and explicit behavior for false scalar masks. Good tests are empty slices, masked slices with no true entries, and reductions over non-leading dimensions.
