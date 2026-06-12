# Research: sources/gcc/libgfortran/generated/minval_m16.c

## Purpose
Implements dimension-reducing `MINVAL` for the generated `m16` specialization using `gfc_array_m16` descriptors. It exports `minval_m16`, `mminval_m16`, and `sminval_m16`.

## Important APIs/data structures
The key data structures are `gfc_array_m16` for source/result arrays and `gfc_array_l1` for masks. Descriptor traversal uses libgfortran rank, extent, and stride macros; shape setup uses `GFC_DIMENSION_SET`; allocation uses `xmallocarray`; and optional bounds validation uses `bounds_ifunction_return` plus `bounds_equal_extents`. Type defaults are `GFC_UINTEGER_16_HUGE`, optional `GFC_UINTEGER_16_INFINITY`, and optional `GFC_UINTEGER_16_QUIET_NAN`.

## Control flow
`minval_m16` checks the requested dimension, removes it from the output shape, allocates or validates the result descriptor, and then scans the reduced-dimension slice for each output cell. Empty reduced extents write `GFC_UINTEGER_16_HUGE`. Under `QUIET_NAN` builds, the code first searches for a comparable seed and may return `GFC_UINTEGER_16_QUIET_NAN` when no comparable value exists. `mminval_m16` performs the same scan with a parallel array mask and returns `HUGE` when the mask selects nothing. `sminval_m16` either delegates or fills the result with `GFC_UINTEGER_16_HUGE`.

## Dependencies
Includes `libgfortran.h` only and is guarded by `HAVE_GFC_UINTEGER_16 && HAVE_GFC_UINTEGER_16`.

## Integration points
The exported helpers fit into libgfortran’s generated reduction runtime and are called by lowered `MINVAL` expressions on the `m16` specialization, using standard descriptor and mask conventions.

## Risks
The unused `HAVE_BACK_ARG` template branch appears broken because `back` is not in scope. As with the other numeric reducers, compile-time support for infinity or quiet NaN changes observable results. Large-kind descriptor arithmetic is a likely place for latent portability bugs.

## Test/build signals
The file contains dimension validation, optional shape checks, and explicit scalar-mask false filling. Good tests include large-element-kind arrays, empty slices, all-false masks, and non-contiguous layouts.
