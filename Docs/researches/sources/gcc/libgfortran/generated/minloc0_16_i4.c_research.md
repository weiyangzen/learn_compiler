# Research: sources/gcc/libgfortran/generated/minloc0_16_i4.c

## Purpose
This file implements the generated whole-array `MINLOC` runtime for `INTEGER(4)` arrays with `INTEGER(16)` result coordinates. It exports `minloc0_16_i4`, `mminloc0_16_i4`, and `sminloc0_16_i4`.

## Important APIs/Data Structures
- `gfc_array_i4` is the input descriptor and `gfc_array_i16` is the output descriptor.
- The result is a one-dimensional vector of one-based coordinates, one slot per source rank.
- `back` influences whether equal minima replace the current result.
- Descriptor state is carried in `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and `dstride`.

## Control Flow
The unmasked path allocates the result when needed, rejects rank-zero input, returns zeros on empty extents, sets default coordinates to one, then scans the full array with descriptor strides while tracking the current minimum. When `back` is false it updates only on strict improvement; when true it also updates on equality. The masked path adds mask normalization and extent checks, starts with a zero vector, and only admits elements whose logical mask is true. The scalar-mask wrapper is a short circuit that either calls the unmasked reducer or returns zeros immediately.

## Dependencies
Dependencies include `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. The build gate is `HAVE_GFC_INTEGER_4 && HAVE_GFC_INTEGER_16`.

## Integration Points
These functions are linked into libgfortran's intrinsic runtime and called by lowered `MINLOC` expressions on `INTEGER(4)` arrays when the requested result kind is 16. They share the same descriptor-allocation protocol as other generated reducers.

## Risks
The result kind is wider than the input kind, so portability depends on 16-byte integer support. The template's optional quiet-NaN bootstrap branch is mostly an artifact for integer kinds but still complicates maintenance. Wrong stride metadata would damage both the scan order and the stored coordinates.

## Test/Build Signals
Expected build signal is successful compilation only when both kind macros are defined. Valuable tests cover duplicate minima with `back`, empty extents, all-false masks, rank mismatch on preallocated results, and logical masks stored in multiple runtime kinds.
