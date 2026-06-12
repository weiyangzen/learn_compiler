# Research: sources/gcc/libgfortran/generated/maxloc0_8_r8.c

## Purpose
Implements the libgfortran full-array `MAXLOC` specialization for `REAL(KIND=8)` input. It returns a rank-1 vector of 8-byte indices for the maximal element and includes array-mask, scalar-mask, and `BACK` variants.

## Important APIs/Data Structures
- Exported functions are `maxloc0_8_r8`, `mmaxloc0_8_r8`, and `smaxloc0_8_r8`.
- `gfc_array_i8` stores the return indices, `gfc_array_r8` stores the input values, and `gfc_array_l1` stores optional logical masks.
- The code uses `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_iforeach_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `runtime_error`, and `compile_options.bounds_check`.

## Control Flow
The main routine rejects nonpositive rank, allocates or validates the return descriptor, and records source strides and extents. Empty dimensions immediately yield an all-zero result vector. Otherwise the code manually traverses the multidimensional descriptor with `count[]` rollover. `maxval` starts from `-INFINITY` or `-HUGE`; if a quiet-NaN macro is available, a bootstrap pass seeds the first usable value before the normal comparison loop. Equal values replace the current best only when `back` is true. The masked routine runs the same search while advancing a normalized logical mask. The scalar-mask wrapper either delegates or writes zeros for a false mask.

## Dependencies
Depends on `libgfortran.h` and `assert.h`. Build guards require `HAVE_GFC_REAL_8` and `HAVE_GFC_INTEGER_8`; optional branches depend on `GFC_REAL_8_INFINITY`, `GFC_REAL_8_HUGE`, `GFC_REAL_8_QUIET_NAN`, and `HAVE_GFC_LOGICAL_16`.

## Integration Points
This specialization is used by compiler-generated `MAXLOC` calls on kind-8 real arrays whose result indices are 8-byte integers. It integrates with the shared libgfortran descriptor ABI and common bounds-checking utilities.

## Risks
The real-kind bootstrap and tie logic are generated and easy to drift across siblings. Incorrect stride metadata from callers can silently break traversal of sections or transposed arrays. Because this is runtime code, mask-size conversion bugs would surface only under specific logical kinds.

## Test/Build Signals
There is no embedded test harness. Strong signals are successful compilation with the required type guards, runtime tests for `BACK`, NaN, and masked-no-match behavior, and bounds-check builds that hit descriptor validation code.
