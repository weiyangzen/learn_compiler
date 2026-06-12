# Research: sources/gcc/libgfortran/generated/maxval_r17.c

## Purpose
This generated libgfortran source implements the Fortran `MAXVAL` intrinsic for `REAL(17)` arrays when reducing along one dimension. It exports three runtime entry points: `maxval_r17` for the unmasked reduction, `mmaxval_r17` for array masks, and `smaxval_r17` for scalar masks.

## Important APIs/Data Structures
- `gfc_array_r17` descriptors carry the source and destination arrays.
- `index_type count[]`, `extent[]`, `sstride[]`, `dstride[]`, and `mstride[]` drive descriptor-aware traversal.
- `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, and `GFC_DIMENSION_SET` decode and build Fortran descriptors.
- `GFC_REAL_17_INFINITY`, `GFC_REAL_17_HUGE`, and `GFC_REAL_17_QUIET_NAN` select the initial reduction identity and NaN handling.

## Control Flow
`maxval_r17` validates the requested dimension, drops that axis from the return rank, allocates or bounds-checks `retarray`, then iterates slice by slice. For each slice it walks `len` elements using `delta`, starts from `-INFINITY` or `-HUGE`, and updates the running maximum while preserving the generated NaN special case. `mmaxval_r17` adds logical-mask normalization through `GFOR_POINTER_TO_L1`, checks mask extents, and ignores unselected elements; if no element is selected it leaves the slice at `-HUGE`. `smaxval_r17` delegates to the main reducer when the scalar mask is true and otherwise allocates or validates the return array and fills every result element with the empty-set value `-GFC_REAL_17_HUGE`.

## Dependencies
The file depends on `libgfortran.h`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and the generated availability macros `HAVE_GFC_REAL_17`. It also relies on the logical-mask byte-stride helpers in the runtime descriptor layer.

## Integration Points
These exported symbols are runtime targets for compiler lowering of `MAXVAL(array, dim=..., mask=...)` when the operand kind is `REAL(17)`. The generated descriptor protocol matches the rest of libgfortran's intrinsic helpers, so callers can pass either preallocated result descriptors or null `base_addr` descriptors for runtime allocation.

## Risks
`REAL(17)` support is platform dependent, so this file is only relevant where that kind exists. Empty extents are normalized to zero and can silently produce empty-set results. NaN behavior is macro-controlled and subtle in the masked path, where an all-false mask yields `-HUGE` but masked NaN-only slices can produce a quiet NaN.

## Test/Build Signals
Compilation is gated by `HAVE_GFC_REAL_17`. Useful validation signals are successful builds on targets with `REAL(17)` support, runtime checks for invalid `dim`, preallocated-result bounds checking, empty reduction axes, all-false masks, and slices containing NaNs and ordinary maxima.
