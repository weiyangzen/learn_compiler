# Research: sources/gcc/libgfortran/generated/maxloc1_8_i8.c

## Purpose
This specialization implements `MAXLOC` where both the source elements and the result indices are `INTEGER(8)`. It is the standard generated libgfortran pattern with plain, array-masked, and scalar-masked entry points.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_8_i8`, `mmaxloc1_8_i8`, `smaxloc1_8_i8`.
- Descriptor types: `gfc_array_i8` for both source and result, plus `gfc_array_l1` for array masks.
- Descriptor/runtime helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Reduction state: arrays of extents and strides, slice-local `GFC_INTEGER_8 maxval`, and 1-based `result`.

## Control Flow
- `maxloc1_8_i8` converts the Fortran `DIM` argument to zero-based form, determines the output rank, allocates or validates the destination descriptor, and then visits each reduced slice.
- Each slice scan maintains the maximum value seen so far and updates the location according to the `back` tie-breaking rule.
- `mmaxloc1_8_i8` adds array-mask normalization and shape checks, then executes the same comparison logic only where the mask is true.
- `smaxloc1_8_i8` either defers to the plain reducer or fills the reduced output with zeros when the scalar mask is false.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Guarded by `HAVE_GFC_INTEGER_8` for both the source and the result type.
- Depends on core libgfortran descriptor accessors, allocation, bounds checking, and runtime error machinery.

## Integration Points
- This is the runtime target for `MAXLOC` on `INTEGER(8)` arrays with `INTEGER(8)` results.
- It interoperates with front-end generated descriptors and Fortran’s 1-based indexing expectations.
- The separate masked entry points let the front end pick the right runtime helper based on the `MASK=` expression form.

## Risks
- Large-array indexing is supported by the 8-byte result kind, but the implementation still relies on correct descriptor metadata to avoid traversal errors.
- Empty reduced extents and all-false masks surface as zero results, which is correct for the intrinsic but easy to misread during debugging.
- Template-level changes can impact this variant and every neighboring integer MAXLOC file at once.

## Test/Build Signals
- `export_proto(...)` shows these are externally visible runtime helpers.
- The file enforces `DIM` validity and destination shape constraints at runtime, with additional mask extent checks when bounds checking is enabled.
- No dedicated tests are embedded in the source; build coverage depends on the generator pipeline and libgfortran’s runtime test suite elsewhere.
