# Research: sources/gcc/libgfortran/generated/minloc0_16_i2.c

## Purpose
This generated file implements `MINLOC` for `INTEGER(2)` arrays while returning `INTEGER(16)` location indices. It exposes unmasked, array-masked, and scalar-mask forms through `minloc0_16_i2`, `mminloc0_16_i2`, and `sminloc0_16_i2`.

## Important APIs/Data Structures
- `gfc_array_i2` carries the source data and `gfc_array_i16` carries the rank-length result vector.
- `GFC_LOGICAL_4 back` selects last-match versus first-match tie behavior.
- Traversal is descriptor-based via `count[]`, `extent[]`, `sstride[]`, optional `mstride[]`, and `dstride`.
- The template uses `GFC_INTEGER_2_INFINITY` or `GFC_INTEGER_2_HUGE` as the initial minimum sentinel.

## Control Flow
`minloc0_16_i2` validates positive rank, allocates the result vector when necessary, converts any empty dimension into an immediate all-zero answer, and otherwise initializes the result indices to one before scanning the whole array. Each time a better minimum is found, it writes one-based coordinates into the result vector. `mminloc0_16_i2` adds mask extent checking and logical-kind normalization, then performs the same walk but only when `*mbase` is true, leaving the result zero when no masked element qualifies. `sminloc0_16_i2` either reuses the unmasked implementation or returns an all-zero vector if the scalar mask is false.

## Dependencies
The file depends on `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. Build availability is guarded by `HAVE_GFC_INTEGER_2` and `HAVE_GFC_INTEGER_16`.

## Integration Points
These routines are the runtime implementation used when the Fortran front end lowers whole-array `MINLOC` on `INTEGER(2)` operands with `KIND=16` results. The descriptor ABI and runtime allocation path match the rest of libgfortran.

## Risks
Because the output uses 16-byte integers, support is target dependent even though the input type is small. Duplicate minima are sensitive to `back`, and all-false masks intentionally leave zeros in the result instead of any sentinel coordinate. The generated traversal assumes descriptor strides are correct for possibly noncontiguous arrays.

## Test/Build Signals
This file should compile only when both required kind macros are available. Good tests include empty extents, duplicated minimum values with both `back` settings, noncontiguous array descriptors, array masks with different logical storage sizes, and bounds-checked preallocated results.
