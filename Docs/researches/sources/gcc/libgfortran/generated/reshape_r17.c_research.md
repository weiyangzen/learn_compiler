# Research: sources/gcc/libgfortran/generated/reshape_r17.c

## Purpose
Implements the `RESHAPE` intrinsic for `GFC_REAL_17` arrays in libgfortran. It is the kind-specialized runtime entry that produces a reshaped destination array and uses `PAD` values when needed.

## Important APIs/data structures
The exported symbol is `reshape_r17`, with `gfc_array_r17` descriptors for `ret`, `source`, and `pad`. `shape` and `order` use the local one-dimensional `shape_type`, and the code relies on descriptor helpers, `xmallocarray`, `runtime_error`, `GFC_ASSERT`, `reshape_packed`, and bounds-check support.

## Control flow
`reshape_r17` computes the requested rank and extents from `shape`, allocates `ret` if necessary, and exits early for an empty result. It performs optional consistency checks on result extents, source capacity, and the `ORDER` permutation, then either uses the contiguous helper path or falls back to explicit nested iteration that advances through source elements and cycles through pad elements once the source is exhausted.

## Dependencies
Depends on `libgfortran.h` and is compiled only when `HAVE_GFC_REAL_17` is available. That makes it one of the more target-specific specializations in the family.

## Integration points
This file is one generated member of libgfortran’s reshape implementation matrix and is selected for real(kind=17) lowering. It uses the same runtime descriptor conventions as the surrounding intrinsic support code.

## Risks
The unusual precision kind makes build portability a concern. Runtime risks center on incorrect `ORDER` data, descriptor mismatches between caller and callee, and the complexity of the manual stride/counter fallback for noncontiguous arrays.

## Test/build signals
The code shape is consistent with the rest of the generated reshape family, which suggests it is template-maintained. No local tests are embedded, so confidence depends on builds where `HAVE_GFC_REAL_17` is true and on intrinsic regression suites that include this kind.
