# Research: sources/gcc/libgfortran/generated/minloc0_8_m8.c

## Purpose
- This generated specialization implements full-array `MINLOC` for `UNSIGNED(8)` arrays with `INTEGER(8)` coordinate results.
- It exports `minloc0_8_m8`, `mminloc0_8_m8`, and `sminloc0_8_m8`.

## Important APIs/Data Structures
- `gfc_array_m8 *array` is the source descriptor over `GFC_UINTEGER_8`.
- `gfc_array_i8 *retarray` stores the one-based location vector as `GFC_INTEGER_8`.
- Descriptor helpers and the arrays `count[]`, `extent[]`, `sstride[]`, and `mstride[]` drive traversal.
- Array-mask support depends on `gfc_array_l1`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFOR_POINTER_TO_L1`.

## Control Flow
- The code validates rank, allocates or checks the output descriptor, and zero-fills for empty reductions.
- `minloc0_8_m8` performs the unmasked scan, using `back` to select first or last coordinates for equal minima.
- `mminloc0_8_m8` filters candidates by the logical mask and leaves zeros when the mask selects nothing.
- `sminloc0_8_m8` is the scalar-mask wrapper.

## Dependencies
- `libgfortran.h` supplies descriptor metadata, runtime support, mask conversion, and `export_proto`.
- `<assert.h>` is included but not behaviorally important.
- Build guard: `HAVE_GFC_UINTEGER_8 && HAVE_GFC_INTEGER_8`.

## Integration Points
- These symbols service compiler-lowered `MINLOC` on `UNSIGNED(8)` arrays with `INTEGER(8)` result kind.
- The output descriptor follows the same internal-allocation contract used elsewhere in libgfortran reductions.
- This file is the unsigned sibling of `minloc0_8_i8.c` and a peer of the real-valued specializations.

## Risks
- The masked numeric `BACK` path again appears vulnerable to mask/data desynchronization because only `base` visibly advances in the inner loop.
- Pointer arithmetic across ranks and slices is efficient but hard to audit without tracing.
- Template duplication means subtle logic bugs can propagate broadly across the family.

## Test/Build Signals
- `export_proto` exposes the three runtime helpers.
- Regression coverage should include tied minima, masked no-hit cases, empty extents, and non-unit strides.
- Because source and result both use 8-byte scalar storage, this file is a useful sanity check for the shared numeric template without result-kind truncation concerns.
