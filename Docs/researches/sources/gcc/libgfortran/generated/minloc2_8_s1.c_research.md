# Research: sources/gcc/libgfortran/generated/minloc2_8_s1.c

## Purpose
Implements the generated libgfortran `MINLOC` specialization for one-dimensional `CHARACTER(KIND=1)` arrays and returns an `INTEGER(8)` location. The file exports plain, array-mask, and scalar-mask entry points: `minloc2_8_s1`, `mminloc2_8_s1`, and `sminloc2_8_s1`.

## Important APIs/data structures
Uses `gfc_array_s1` for the source array, `gfc_array_l1` for array masks, `index_type` for descriptor math, and `gfc_charlen_type` for element length. `compare_fcn` delegates to `memcmp` for byte-sized elements and `memcmp_char4` otherwise. Descriptor access is entirely through `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFOR_POINTER_TO_L1`.

## Control flow
`minloc2_8_s1` returns `0` for empty extent, computes the byte stride as descriptor stride times string length, then scans linearly while tracking the best element and its 1-based index. The `back` flag changes tie handling from first minimum (`<`) to last minimum (`<=`). `mminloc2_8_s1` normalizes the logical mask storage, searches for the first true mask element to seed the reduction, returns `0` if the mask selects nothing, then continues the same minimum search over masked elements only. `sminloc2_8_s1` is just a scalar-mask wrapper that either delegates or returns `0`.

## Dependencies
Includes `libgfortran.h`, `<stdlib.h>`, `<string.h>`, and `<assert.h>`. The whole file is gated by `HAVE_GFC_UINTEGER_1 && HAVE_GFC_INTEGER_8`.

## Integration points
The exported symbols are runtime helpers for front-end lowered `MINLOC` calls on character arrays. Callers must supply a valid descriptor, the Fortran character length, and a logical mask descriptor compatible with libgfortran’s logical kind conversion rules.

## Risks
The masked implementation tracks the current best value in a variable named `maxval`, which does not match the minimum-search behavior and can mislead maintenance work. Mask-kind validation aborts with `internal_error`, so descriptor corruption is fatal. Non-unit strides and length-scaled pointer arithmetic are central correctness points for sliced or non-contiguous character arrays.

## Test/build signals
The file has explicit empty-array and empty-mask returns, compile-time guard coverage, and exported prototypes but no local self-test. Useful regression cases are `back` tie-breaking, all-false masks, non-contiguous descriptors, and varying character lengths.
