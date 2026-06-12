# Research: sources/gcc/libgfortran/generated/unpack_r8.c

## Purpose
This generated file provides the `REAL(8)` specialization of the Fortran `UNPACK` intrinsic. It rebuilds an array shaped like `MASK`, taking values from a rank-1 `VECTOR` when mask elements are true and from either a scalar field or array field when they are false.

## Important APIs/Data Structures
`unpack0_r8` handles scalar `FIELD`; `unpack1_r8` handles array `FIELD`. Both operate on libgfortran descriptors such as `gfc_array_r8` and `gfc_array_l1`, use `GFC_DESCRIPTOR_*`/`GFC_DIMENSION_SET` macros for rank, extent, stride, and bounds, and normalize logical storage with `GFOR_POINTER_TO_L1`.

## Control Flow
Each entry point first validates the logical element size and converts mask access to `GFC_LOGICAL_1` semantics. If `ret->base_addr` is null, the routine synthesizes the result descriptor from the mask shape and allocates storage. The main loop then walks the multidimensional descriptor in element order using `count[]`/`extent[]`, copies from `VECTOR` on true mask bits, and otherwise uses either the scalar field value or the current element of the field array.

## Dependencies
The file depends on `libgfortran.h`, descriptor helpers, `xmallocarray`, `runtime_error`, and `<string.h>`. It is compiled only when `HAVE_GFC_REAL_8` is enabled, and it optionally supports 16-byte logicals.

## Integration Points
This file is part of the generated intrinsic-specialization layer. Front-end lowering or generic dispatcher code selects this routine when `UNPACK` resolves to `REAL(8)` results, and the descriptor contract must stay consistent with other generated `unpack_*` variants.

## Risks
The implementation assumes the `VECTOR` has enough elements for true mask entries; that requirement is enforced by the Fortran contract rather than by local checks. Descriptor mistakes, unusual logical kinds, or mismatched field/mask shapes would produce runtime failures or silent corruption. The hand-written multidimensional iteration is also easy to break during generator changes.

## Test/Build Signals
Build coverage is mostly compile-time: `HAVE_GFC_REAL_8` and logical-kind feature macros gate the file. Runtime confidence should come from libgfortran intrinsic tests that exercise allocated and preallocated results, scalar versus array field cases, zero-sized extents, and non-unit strides.
