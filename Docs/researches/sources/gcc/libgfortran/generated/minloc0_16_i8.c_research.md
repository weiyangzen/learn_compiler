# Research: sources/gcc/libgfortran/generated/minloc0_16_i8.c

## Purpose
This generated runtime source handles whole-array `MINLOC` for `INTEGER(8)` operands with `INTEGER(16)` output indices. It supplies `minloc0_16_i8`, `mminloc0_16_i8`, and `sminloc0_16_i8`.

## Important APIs/Data Structures
- `gfc_array_i8` is the source descriptor type and `gfc_array_i16` is the destination descriptor type.
- `back` selects last-equal versus first-equal minimum semantics.
- The traversal state is held in `count[]`, `extent[]`, `sstride[]`, optional `mstride[]`, and result stride `dstride`.
- The minimum baseline comes from `GFC_INTEGER_8_INFINITY` or `GFC_INTEGER_8_HUGE`.

## Control Flow
`minloc0_16_i8` validates rank, allocates or checks the output vector, returns zeros when any extent is empty, and otherwise scans the full array while writing one-based coordinates whenever a new winning minimum is found. `mminloc0_16_i8` adds bounds checking against the mask descriptor, converts arbitrary logical storage kinds into `LOGICAL(1)` access, and only updates on masked-in elements, so an all-false mask leaves the output at zero. `sminloc0_16_i8` is the scalar-mask path that bypasses traversal entirely when the mask is false.

## Dependencies
The implementation depends on `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. It is compiled only when `HAVE_GFC_INTEGER_8` and `HAVE_GFC_INTEGER_16` are present.

## Integration Points
The exported routines are runtime hooks used by compiler lowering of `MINLOC` on 8-byte integer arrays with 16-byte result indices. They integrate through the standard descriptor ABI, including caller-owned or runtime-allocated result descriptors.

## Risks
This variant depends on target support for 16-byte result integers. Duplicate minima are easy to mishandle if `back` coverage is weak. The template is entirely descriptor-driven, so noncontiguous or sliced arrays rely on stride correctness rather than contiguous assumptions.

## Test/Build Signals
Build gating comes from the two `HAVE_GFC_INTEGER_*` macros. Strong tests include noncontiguous inputs, empty extents, all-false masks, duplicate minima with both `back` values, and preallocated result descriptors with bounds checking enabled.
