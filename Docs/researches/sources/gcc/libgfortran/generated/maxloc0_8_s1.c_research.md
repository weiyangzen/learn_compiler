# Research: sources/gcc/libgfortran/generated/maxloc0_8_s1.c

## Purpose
Implements the libgfortran full-array `MAXLOC` specialization for `CHARACTER(KIND=1)` arrays returning 8-byte indices. It finds the lexicographically greatest element over the entire array, supports `BACK`, and provides masked plus scalar-mask variants.

## Important APIs/Data Structures
- Entry points are `maxloc0_8_s1`, `mmaxloc0_8_s1`, and `smaxloc0_8_s1`.
- `compare_fcn` is the key helper; it dispatches to `memcmp` or `memcmp_char4` depending on element width assumptions.
- `gfc_array_i8` is the result descriptor, `gfc_array_s1` is the source descriptor, and `gfc_array_l1` is the optional mask descriptor.
- The code uses `gfc_charlen_type len`, `GFC_DESCRIPTOR_*` metadata helpers, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_iforeach_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `runtime_error`.

## Control Flow
The routine validates rank, allocates or verifies the rank-1 result descriptor, and multiplies source strides by `len` so pointer arithmetic advances by full character elements. Empty extents return zeros. The main traversal uses manual multidimensional rollover and tracks `maxval` as a pointer to the best string seen so far; `compare_fcn` performs lexicographic comparison, with `back` selecting `>=` versus `>` tie replacement. The masked variant normalizes logical masks and only evaluates elements whose mask entry is true. The scalar-mask wrapper either delegates to the main search or writes an all-zero result vector.

## Dependencies
Depends on `libgfortran.h`, `stdlib.h`, `string.h`, `assert.h`, and `limits.h`. Compilation is guarded by `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_8`; optional mask support depends on `HAVE_GFC_LOGICAL_16`.

## Integration Points
Used by compiler-lowered `MAXLOC` for character(kind=1) arrays. It must align with libgfortran character storage conventions, descriptor layout, and runtime mask coercion behavior.

## Risks
Character comparisons depend on byte-level ordering and correct `len` propagation. Because the best value is stored as a raw pointer into the source array, traversal bugs can produce hard-to-diagnose aliasing errors. This file also diverges from numeric variants by using lexicographic comparison instead of sentinel-based initialization.

## Test/Build Signals
There are no local tests in the file. Relevant signals are successful compilation with character support enabled, runtime tests covering varying string lengths and `BACK` ties, and masked calls on noncontiguous character sections where stride-by-`len` handling matters.
