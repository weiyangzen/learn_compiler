# Research: sources/gcc/libgfortran/generated/minloc0_4_i1.c

## Purpose
This generated file implements whole-array `MINLOC` for `INTEGER(1)` arrays with `INTEGER(4)` result coordinates. It exports `minloc0_4_i1`, `mminloc0_4_i1`, and `sminloc0_4_i1`.

## Important APIs/Data Structures
- `gfc_array_i1` is the source descriptor and `gfc_array_i4` is the result descriptor.
- The result is a rank-length vector of one-based coordinates stored in 4-byte integers.
- `back` controls whether later equal minima replace earlier ones.
- `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and `dstride` are the traversal state.

## Control Flow
`minloc0_4_i1` checks rank, allocates or validates the destination vector, returns zeros on empty extents, initializes coordinates to one, and scans the full array while tracking the current minimum. It writes a new coordinate vector whenever the current element is smaller, or equal with `back` enabled. `mminloc0_4_i1` adds mask extent validation and logical-kind normalization, then only updates from mask-true elements, leaving zeros when no element is selected. `sminloc0_4_i1` is the scalar-mask helper that either delegates or zero-fills.

## Dependencies
The file uses `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. Build gating is `HAVE_GFC_INTEGER_1 && HAVE_GFC_INTEGER_4`.

## Integration Points
These entry points are used by lowered `MINLOC` expressions on `INTEGER(1)` arrays when the result kind is 4. They integrate through libgfortran's standard descriptor ABI and runtime allocation path.

## Risks
Because the result kind is only 4 bytes, extremely large coordinates could overflow on exotic shapes even though ordinary ranks are small. Tie behavior depends on `back`, and all-false masks correctly return zeros rather than one-based defaults. The generated template still contains optional NaN bootstrap code that is not normally active for integer builds.

## Test/Build Signals
The expected build signal is successful compilation only when both kind macros are present. Good tests include duplicate minima with both `back` values, empty extents, all-false masks, noncontiguous descriptors, and preallocated outputs with bounds checking enabled.
