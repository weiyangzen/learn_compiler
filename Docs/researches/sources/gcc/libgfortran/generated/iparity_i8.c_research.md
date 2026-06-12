# Research: sources/gcc/libgfortran/generated/iparity_i8.c
## Purpose
This generated runtime file implements the Fortran `IPARITY` reduction for `INTEGER(8)` arrays, covering plain, array-masked, and scalar-masked forms.

## Important APIs/data structures
The file operates on `gfc_array_i8` descriptors for source/result arrays and `gfc_array_l1` for array masks. Iteration is driven by `index_type` arrays for counts, extents, source strides, destination strides, and mask strides. Descriptor/runtime helpers include `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, and `GFOR_POINTER_TO_L1`.

## Control flow
`iparity_i8` validates the requested dimension, computes the reduced result shape and reduction stride/length, allocates or validates the return descriptor, and traverses all outer coordinates with an odometer loop. Each slice is reduced with bitwise XOR across the chosen dimension, with zero produced for empty reductions. `miparity_i8` mirrors that logic but also normalizes the logical mask representation and only XORs values whose mask entry is true. `siparity_i8` dispatches to the unmasked routine when the scalar mask is absent or true; otherwise it creates or validates the reduced result shape and fills it with zeros.

## Dependencies
The file includes `libgfortran.h` and is compiled only under `HAVE_GFC_INTEGER_8`, although the preprocessor condition repeats that macro. Additional conditional paths depend on `HAVE_BACK_ARG` and optionally `HAVE_GFC_LOGICAL_16`.

## Integration points
This file is the libgfortran runtime backend used by compiler-generated `IPARITY` calls on 8-byte integers. It integrates with the descriptor ABI, runtime allocation rules, and optional bounds-check diagnostics.

## Risks
All three entry points assume descriptor metadata is trustworthy; invalid ranks, extents, or strides can lead to runtime errors or incorrect traversal. Mask-kind reinterpretation via byte strides can silently skew parity if the mask descriptor is malformed. The scalar-false case intentionally never reads the source array and instead returns an all-zero reduced result.

## Test/build signals
No dedicated tests are embedded here. The main build signal is `HAVE_GFC_INTEGER_8`, and runtime diagnostics name `IPARITY` when descriptor or argument validation fails.
