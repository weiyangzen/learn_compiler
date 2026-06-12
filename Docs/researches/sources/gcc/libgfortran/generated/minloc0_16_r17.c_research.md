# Research: sources/gcc/libgfortran/generated/minloc0_16_r17.c

## Purpose
This generated source implements whole-array `MINLOC` for `REAL(17)` arrays, returning `INTEGER(16)` coordinates. It exposes `minloc0_16_r17`, `mminloc0_16_r17`, and `sminloc0_16_r17`.

## Important APIs/Data Structures
- `gfc_array_r17` supplies source elements and `gfc_array_i16` holds the coordinate vector.
- `back` selects whether equal minima update the answer.
- `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and `dstride` hold the traversal state.
- `GFC_REAL_17_INFINITY`, `GFC_REAL_17_HUGE`, and `GFC_REAL_17_QUIET_NAN` drive the initial baseline and NaN bootstrap logic.

## Control Flow
`minloc0_16_r17` validates rank, allocates or bounds-checks the destination vector, zeros the answer for empty extents, and otherwise scans the full array while recording one-based coordinates for the current minimum. When quiet-NaN support is enabled, the generated `fast` path delays normal comparison until it finds an ordered baseline. `mminloc0_16_r17` adds logical mask normalization and extent checks, only considers elements selected by the mask, and leaves the result zero if nothing is selected. `sminloc0_16_r17` is the scalar-mask short circuit that either delegates or zero-fills.

## Dependencies
The file relies on `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. Build-time support requires `HAVE_GFC_REAL_17` and `HAVE_GFC_INTEGER_16`.

## Integration Points
These entry points are part of libgfortran's lowered intrinsic runtime for `MINLOC` on extended-precision real arrays with 16-byte result indices. They plug into the shared descriptor ABI used across generated intrinsics.

## Risks
`REAL(17)` availability is highly target specific, so this code can be easy to miss in testing. NaN and equal-minimum handling are the main semantic traps. The all-zero masked result is correct for no selected elements but differs sharply from the unmasked path's default one-based initialization.

## Test/Build Signals
Expected build signal is conditional compilation only on targets with both required kinds. Strong tests cover NaN-only and mixed NaN/floating minima, duplicate minima under both `back` settings, empty extents, and all-false masks.
