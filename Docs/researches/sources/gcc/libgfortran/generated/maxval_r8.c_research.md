# Research: sources/gcc/libgfortran/generated/maxval_r8.c

## Purpose
This generated source implements `MAXVAL` for `REAL(8)` arrays inside libgfortran. It exports `maxval_r8`, `mmaxval_r8`, and `smaxval_r8` for plain reductions, array-mask reductions, and scalar-mask reductions.

## Important APIs/Data Structures
- `gfc_array_r8` descriptors represent the input array and the reduced result array.
- `index_type` work arrays hold extents, strides, and multidimensional counters for the collapsed iteration space.
- `GFC_DESCRIPTOR_*` macros supply rank, extent, and stride information and configure `retarray` dimensions.
- `GFC_REAL_8_INFINITY`, `GFC_REAL_8_HUGE`, and `GFC_REAL_8_QUIET_NAN` drive identity selection and NaN propagation behavior.

## Control Flow
`maxval_r8` validates `pdim`, computes the rank-one-lower result shape, allocates or validates the result descriptor, and then iterates over every remaining slice while scanning the removed dimension with stride `delta`. Each slice begins from `-INFINITY` or `-HUGE`; empty reductions are forced to `-HUGE`, and the quiet-NaN code path can force a NaN result when no ordered baseline is found. `mmaxval_r8` adds mask descriptor normalization and mask-extent checks, advancing `mbase` in byte strides alongside the numeric source. `smaxval_r8` handles scalar masks by either delegating to the main routine or filling the result with the empty-set identity when the scalar mask is false.

## Dependencies
The file pulls in `libgfortran.h` and relies on `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and logical-mask conversion helpers such as `GFOR_POINTER_TO_L1`. Compilation is gated by `HAVE_GFC_REAL_8`.

## Integration Points
These routines are runtime endpoints for lowered `MAXVAL` calls on `REAL(8)` arrays. They fit into libgfortran's descriptor-based ABI, allowing the front end and other runtime helpers to share one allocation and bounds-checking model.

## Risks
Incorrect descriptor strides would corrupt both source traversal and result writes because the loops are entirely descriptor-driven. NaN handling is dependent on generated macros rather than hard-coded IEEE tests. The all-false scalar-mask path intentionally avoids touching the source array, so a caller expecting side effects from source traversal would be wrong.

## Test/Build Signals
The file should only build when `HAVE_GFC_REAL_8` is defined. Useful test coverage includes invalid `dim`, zero-length reduction axes, noncontiguous descriptors, preallocated result bounds checks, all-false masks, and `REAL(8)` inputs containing NaNs and normal maxima.
