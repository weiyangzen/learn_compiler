# Research: sources/gcc/libgfortran/generated/minloc0_16_r8.c

## Purpose
This generated source implements whole-array `MINLOC` for `REAL(8)` arrays with `INTEGER(16)` coordinates. It provides `minloc0_16_r8`, `mminloc0_16_r8`, and `sminloc0_16_r8`.

## Important APIs/Data Structures
- `gfc_array_r8` is the source descriptor and `gfc_array_i16` is the destination descriptor.
- `back` selects last-equal or first-equal minimum behavior.
- Traversal uses `count[]`, `extent[]`, `sstride[]`, optional `mstride[]`, and destination stride `dstride`.
- `GFC_REAL_8_INFINITY`, `GFC_REAL_8_HUGE`, and `GFC_REAL_8_QUIET_NAN` parameterize the template's baseline and NaN logic.

## Control Flow
The unmasked reducer validates rank, allocates or checks the destination vector, zeroes the result for empty extents, initializes one-based coordinates, and traverses the full array. When quiet NaNs are supported, the generated bootstrap path avoids treating an unordered value as the initial minimum before normal comparisons begin. The masked reducer adds mask extent checking and mask-kind normalization, compares only masked-in elements, and leaves the zero vector untouched if the mask never selects an element. The scalar-mask wrapper simply delegates on true and returns zeros on false.

## Dependencies
The code uses `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. The file is built only when `HAVE_GFC_REAL_8` and `HAVE_GFC_INTEGER_16` are available.

## Integration Points
These functions are part of libgfortran's runtime support for lowered `MINLOC` intrinsics on `REAL(8)` arrays with 16-byte result indices. The descriptor ABI is shared with the rest of the generated intrinsic library.

## Risks
The main correctness edges are NaNs, duplicate minima, and all-false masks. A sliced or noncontiguous array depends entirely on correct descriptor strides because there is no contiguous fast path. The wide result kind means some targets will not build this variant at all.

## Test/Build Signals
Expected build behavior is conditional compilation behind both kind macros. Strong tests cover NaNs, tied minima under both `back` settings, empty extents, all-false masks, and runtime bounds checking for output and mask descriptors.
