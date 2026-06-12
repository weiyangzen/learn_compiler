# Research: sources/gcc/libgfortran/generated/minval_m1.c

## Purpose
Implements dimension-reducing `MINVAL` for the generated `m1` unsigned/magnitude-like array specialization, using `gfc_array_m1` descriptors. It exports `minval_m1`, `mminval_m1`, and `sminval_m1`.

## Important APIs/data structures
The file uses `gfc_array_m1` for source and result arrays, `gfc_array_l1` for masks, and the same descriptor machinery used by the integer reducers: rank/extent/stride macros, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, and `GFOR_POINTER_TO_L1`. Type-specific sentinels come from `GFC_UINTEGER_1_HUGE`, optional `GFC_UINTEGER_1_INFINITY`, and optional `GFC_UINTEGER_1_QUIET_NAN`.

## Control flow
`minval_m1` validates the reduction dimension, constructs the reduced-rank output descriptor, allocates or validates the destination, and then reduces each slice of the source array to one output element. Empty reduced extents produce `GFC_UINTEGER_1_HUGE`; otherwise the function scans the slice for the minimum, with optional comparable-seed handling under `QUIET_NAN` builds. `mminval_m1` performs the same reduction while walking an array mask in parallel and returns `HUGE` when the mask selects nothing. `sminval_m1` either delegates or fills the output with `GFC_UINTEGER_1_HUGE`.

## Dependencies
Depends on `libgfortran.h` and is compiled only when `HAVE_GFC_UINTEGER_1 && HAVE_GFC_UINTEGER_1`.

## Integration points
The exported symbols are part of the generated libgfortran numeric reduction family and follow the same descriptor allocation and mask normalization contracts as the signed integer variants.

## Risks
The dormant `HAVE_BACK_ARG` branch is again suspicious because it forwards an undeclared `back` argument. Compile-time `QUIET_NAN` or `INFINITY` macros alter semantics even though the underlying type is unsigned. Descriptor stride and extent bookkeeping remain the main correctness risk for non-contiguous sections.

## Test/build signals
The file has dimension validation, optional bounds checks, and explicit all-false mask handling. Useful tests cover empty slices, masked reductions with no selected elements, and strided array descriptors for the `m1` specialization.
