# Research: sources/gcc/libgfortran/generated/iparity_i2.c
## Purpose
This generated runtime file implements the Fortran `IPARITY` reduction for `INTEGER(2)` arrays. It contains the unmasked (`iparity_i2`), array-masked (`miparity_i2`), and scalar-masked (`siparity_i2`) forms.

## Important APIs/data structures
The implementation uses `gfc_array_i2` for source/result descriptors and `gfc_array_l1` for array masks. Traversal state is stored in `index_type` arrays for counts, extents, and strides, with descriptor access through `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET`. Runtime helpers include `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, and `GFOR_POINTER_TO_L1`.

## Control flow
`iparity_i2` validates the dimension argument, derives the reduction-axis length/stride, removes that axis from the result shape, and allocates or validates `retarray`. It then visits every remaining coordinate with an odometer loop and XOR-reduces the corresponding `INTEGER(2)` slice, defaulting to zero when the slice is empty. `miparity_i2` adds array-mask normalization and only XORs elements whose mask entry is true. `siparity_i2` dispatches to the unmasked routine when the scalar mask is null or true; otherwise it allocates or validates the reduced result and fills it with zeros.

## Dependencies
The file includes `libgfortran.h` and is compiled under a redundant `#if defined (HAVE_GFC_INTEGER_2) && defined (HAVE_GFC_INTEGER_2)` guard. Masked code paths also reference `HAVE_BACK_ARG` and optionally `HAVE_GFC_LOGICAL_16`.

## Integration points
This file is used by compiler-lowered `IPARITY` intrinsic calls for 2-byte integers. It integrates with libgfortran’s descriptor ABI and optional runtime bounds checking.

## Risks
Bad `DIM` values, mismatched result shapes, or incompatible mask extents become runtime errors, especially when bounds checking is active. The mask path depends on logical-kind reinterpretation by byte stride, which makes descriptor corruption particularly dangerous. Scalar false masks intentionally produce an all-zero reduced result without examining the source array.

## Test/build signals
No direct tests are included. The compile guard `HAVE_GFC_INTEGER_2` is the main build signal, and runtime diagnostics mention `IPARITY` when invalid arguments or descriptors are detected.
