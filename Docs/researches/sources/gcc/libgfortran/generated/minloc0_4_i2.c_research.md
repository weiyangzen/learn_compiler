# Research: sources/gcc/libgfortran/generated/minloc0_4_i2.c

## Purpose
This generated file provides whole-array `MINLOC` for `INTEGER(2)` arrays with `INTEGER(4)` result coordinates. It exports `minloc0_4_i2`, `mminloc0_4_i2`, and `sminloc0_4_i2`.

## Important APIs/Data Structures
- `gfc_array_i2` carries the input elements and `gfc_array_i4` stores the coordinate vector.
- `back` controls tie resolution for repeated minima.
- The descriptor-walk state is `count[]`, `extent[]`, `sstride[]`, optional `mstride[]`, and `dstride`.
- The minimum baseline comes from `GFC_INTEGER_2_INFINITY` or `GFC_INTEGER_2_HUGE`.

## Control Flow
`minloc0_4_i2` validates positive rank, allocates or checks the destination vector, zeroes the result for empty extents, initializes coordinates to one, and scans the full array while updating the result whenever a new minimum wins. `mminloc0_4_i2` adds mask extent checking and logical-kind normalization, then performs the same scan only for elements selected by the mask, leaving zero coordinates if none are selected. `sminloc0_4_i2` is the scalar-mask wrapper that either delegates or returns an all-zero vector.

## Dependencies
The file depends on `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. Compilation requires `HAVE_GFC_INTEGER_2 && HAVE_GFC_INTEGER_4`.

## Integration Points
These exported symbols back lowered `MINLOC` calls on `INTEGER(2)` arrays with result `KIND=4`. They follow libgfortran's usual descriptor ABI and runtime allocation conventions.

## Risks
Result coordinates are stored in 4-byte integers, so this family is narrower than the `_16_` variants. Duplicate minima are sensitive to `back`, and all-false masks intentionally preserve the zero vector. The generated loops assume descriptor strides remain valid for noncontiguous views.

## Test/Build Signals
Build success should be conditional on both required kind macros. Relevant tests include repeated minima, empty extents, all-false masks, sliced arrays with non-unit strides, and bounds-checked preallocated outputs.
