# Research: sources/gcc/libgfortran/generated/minloc0_16_r16.c

## Purpose
This file implements the generated whole-array `MINLOC` runtime for `REAL(16)` arrays with `INTEGER(16)` output coordinates. It exports `minloc0_16_r16`, `mminloc0_16_r16`, and `sminloc0_16_r16`.

## Important APIs/Data Structures
- `gfc_array_r16` is the input descriptor and `gfc_array_i16` is the result descriptor.
- The result is a one-dimensional vector with one-based coordinates for each source dimension.
- `back` determines first-match versus last-match behavior when minima are equal.
- The implementation uses `count[]`, `extent[]`, `sstride[]`, `mstride[]`, and `dstride` for descriptor-driven traversal.

## Control Flow
The unmasked reducer rejects rank-zero arrays, allocates or checks the result vector, returns zeros for empty extents, initializes indices to one, and then scans the entire `REAL(16)` array. A generated `fast` bootstrap path is enabled when quiet-NaN support is available so the code can find an ordered baseline before normal comparisons. The masked reducer adds logical mask normalization, mask extent checking, and zero-initialized outputs so an all-false mask returns zeros. The scalar-mask wrapper either delegates to the unmasked reducer or returns the zero vector immediately.

## Dependencies
It depends on `libgfortran.h`, `assert.h`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `compile_options.bounds_check`, and `GFOR_POINTER_TO_L1`. The build gate is `HAVE_GFC_REAL_16 && HAVE_GFC_INTEGER_16`.

## Integration Points
These routines are linked into the libgfortran runtime for lowered `MINLOC` operations on quad-precision-like operands with 16-byte result coordinates. The caller interface is the standard Fortran descriptor ABI.

## Risks
Both the source kind and result kind are target dependent. Real minima logic must remain correct in the presence of NaNs and equal minima under both `back` settings. Because the loops are descriptor-based, sliced or noncontiguous arrays rely completely on correct stride metadata from the caller.

## Test/Build Signals
Compilation should happen only where both kinds are supported. Useful tests cover NaN handling, duplicate minima with `back` toggled, empty extents, all-false masks, and runtime bounds checking on preallocated results and masks.
