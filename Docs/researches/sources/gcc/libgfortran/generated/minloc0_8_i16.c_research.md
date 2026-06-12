# Research: sources/gcc/libgfortran/generated/minloc0_8_i16.c

## Purpose
- This generated specialization implements full-array `MINLOC` for `INTEGER(16)` arrays and returns coordinates as `INTEGER(8)`.
- The exported entry points are `minloc0_8_i16`, `mminloc0_8_i16`, and `sminloc0_8_i16`.

## Important APIs/Data Structures
- `gfc_array_i16 *array` wraps `GFC_INTEGER_16` source elements.
- `gfc_array_i8 *retarray` stores one-based locations as `GFC_INTEGER_8`.
- Descriptor macros and the state arrays `count[]`, `extent[]`, `sstride[]`, and `mstride[]` encode the multidimensional walk.
- Logical array masks are normalized to `GFC_LOGICAL_1` addressing before use.

## Control Flow
- All variants validate rank, allocate or verify the destination descriptor, and short-circuit empty extents to all-zero output.
- `minloc0_8_i16` scans for the minimum signed 16-byte integer value and uses `back` to choose whether equal minima overwrite prior winners.
- `mminloc0_8_i16` introduces array-mask filtering while preserving a zero vector when no true mask entry exists.
- `sminloc0_8_i16` is the scalar-mask shim around the unmasked reduction.

## Dependencies
- `libgfortran.h` provides descriptors, runtime errors, allocation, mask conversion, and exported prototype support.
- `<assert.h>` is only a generator include.
- The file builds only when `HAVE_GFC_INTEGER_16 && HAVE_GFC_INTEGER_8` is available.

## Integration Points
- Compiler-lowered `MINLOC` over `INTEGER(16)` arrays with `INTEGER(8)` result kind targets these routines.
- The descriptor ABI matches the rest of libgfortran’s reduction helpers, including on-demand allocation.
- This specialization is part of the same generated family as the narrower integer and real variants.

## Risks
- The numeric masked `BACK` inner loop still appears to advance data without an obvious matching mask advance, making it the main correctness concern here.
- `INTEGER(16)` support is platform-dependent and may receive less routine runtime coverage.
- The pointer-rewind logic for multidimensional iteration is efficient but easy to mis-audit.

## Test/Build Signals
- `export_proto` confirms all three entry points are runtime-visible.
- Valuable coverage should include large negative values, tied minima, no-true-mask cases, and non-unit strides.
- This file only compiles on targets exposing both 16-byte and 8-byte integer runtime kinds.
