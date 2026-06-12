# Research: sources/gcc/libgfortran/generated/maxloc0_16_i1.c

## Purpose
This generated file implements `MAXLOC` for `INTEGER(1)` source arrays, returning the location vector as `INTEGER(16)` indices. It covers the unmasked intrinsic, array-mask form, and scalar-mask form.

## Important APIs/Data Structures
- `maxloc0_16_i1`, `mmaxloc0_16_i1`, and `smaxloc0_16_i1`.
- `gfc_array_i1` for source data, `gfc_array_i16` for the result vector, and `gfc_array_l1` for normalized logical masks.
- Descriptor helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`.
- Bounds/mask helpers: `bounds_iforeach_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.

## Control Flow
- Validates positive rank, allocates a rank-length result vector if needed, and optionally checks descriptor compatibility.
- Builds per-dimension `extent`, `count`, and stride arrays; empty extents immediately zero the returned indices.
- Unmasked `maxloc0_16_i1` initializes the answer to all ones and scans the array with a mixed-radix counter, updating on `>` or `>=` depending on the `back` tie-break flag.
- Masked `mmaxloc0_16_i1` delegates to the unmasked routine when `mask == NULL`; otherwise it normalizes the logical mask representation, starts the result at zeros, and only considers elements whose mask entry is true.
- Scalar-mask `smaxloc0_16_i1` either delegates when the scalar mask is absent/true or returns an all-zero location vector.

## Dependencies
- `libgfortran.h` and `<assert.h>`.
- Runtime services `runtime_error`, `xmallocarray`, and descriptor-bound helpers.

## Integration Points
- Used by compiler-emitted runtime calls for `MAXLOC(array[, mask, back])` when the source kind is 1 byte and the result kind is 16 bytes.
- Shares the generated traversal template with the other numeric `maxloc0_16_*` files.

## Risks
- The result is 1-based Fortran indexing, so any caller assuming C-style zero-based positions would be wrong.
- Bounds and mask-shape validation only happen when runtime bounds checking is enabled.
- The template includes optional `*_QUIET_NAN` bootstrap logic even for integer kinds; whether that code is dead or active depends on type macro definitions.
- Unexpected logical mask storage kinds raise a runtime error.

## Test/Build Signals
- Build-gated by `HAVE_GFC_INTEGER_1` and `HAVE_GFC_INTEGER_16`.
- No local tests are present; expected confidence comes from libgfortran `MAXLOC` intrinsic coverage across mask and `back` combinations.
