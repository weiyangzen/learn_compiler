# Research: sources/gcc/libgfortran/generated/maxloc1_8_m4.c

## Purpose
This file implements the `m4` unsigned-storage variant of libgfortran’s generated `MAXLOC` helper, returning `INTEGER(8)` indices. It supports the normal reduction path plus array-mask and scalar-mask forms.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_8_m4`, `mmaxloc1_8_m4`, `smaxloc1_8_m4`.
- Descriptor types: `gfc_array_m4` source, `gfc_array_i8` result, `gfc_array_l1` array mask.
- Shared descriptor helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`.
- Runtime support: `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Reduction state: slice extents/strides, `GFC_UINTEGER_4 maxval`, and 1-based `GFC_INTEGER_8 result`.

## Control Flow
- `maxloc1_8_m4` computes the reduced output descriptor and iterates every slice outside the target dimension, comparing `GFC_UINTEGER_4` values.
- `back` controls whether equal maxima keep the first location or replace it with the later location in the slice.
- `mmaxloc1_8_m4` adds logical mask conversion and validates that the mask descriptor matches the source descriptor in shape before scanning only masked-in elements.
- `smaxloc1_8_m4` skips scanning entirely when the scalar mask is false and instead emits zeros across the reduced output.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Compiles only when `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_8` are defined.
- Depends on libgfortran’s descriptor representation, memory allocation helper, bounds-checking hooks, and logical-mask conversion support.

## Integration Points
- Serves runtime lowering of `MAXLOC` for `m4` source arrays with 8-byte indices.
- Fits the standard libgfortran intrinsic ABI, including reduced-rank descriptors and 1-based location results.
- The separate mask-aware symbols map directly to the form of the caller’s `MASK=` expression.

## Risks
- This specialization is almost entirely template duplication, so correctness fixes should target the generator rather than only this file.
- The code expects result descriptors either to be unallocated or already consistent with the reduced shape; otherwise it stops with runtime diagnostics.
- Traversal safety depends on correct stride metadata supplied by the caller.

## Test/Build Signals
- Entry points are marked for export via `export_proto(...)`.
- Preprocessor guards encode target support requirements for `UINTEGER_4` and `INTEGER_8`.
- Runtime checks validate dimensions, result shape, logical mask size, and extent compatibility, but there is no local unit-test content.
