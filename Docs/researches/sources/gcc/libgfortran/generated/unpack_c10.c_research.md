# Research: sources/gcc/libgfortran/generated/unpack_c10.c

## Purpose
Implements the `UNPACK` intrinsic specialization for `COMPLEX(10)` arrays. The file reconstructs an array shaped like `mask` from a linear `vector`, using either a scalar fallback value (`unpack0_c10`) or an array-valued fallback (`unpack1_c10`) for false mask positions.

## Important APIs/Data Structures
- Uses `gfc_array_c10`, `GFC_COMPLEX_10`, `gfc_array_l1`, `GFC_LOGICAL_1`, and `index_type`.
- Descriptor macros include `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime helpers are `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.
- Traversal state is encoded in `count`, `extent`, `rstride`, `fstride`, and `mstride`, with `vstride0` for linear vector consumption.

## Control Flow
- `unpack0_c10` normalizes the logical mask representation, allocates/populates `ret` from the mask descriptor when needed, and walks the result in mask shape order. Each true mask entry consumes the next `vector` element; each false entry writes the constant `fval`.
- `unpack1_c10` follows the same outer traversal, but false mask entries pull from the aligned `field` array using `fptr` and `fstride`.
- Zero strides are normalized to one for return, mask, vector, and field access so scalar-like descriptors can be traversed uniformly.

## Dependencies
- Depends on `libgfortran.h` for descriptor metadata, allocation, and logical conversion.
- Includes `<string.h>`, although the visible logic here is descriptor- and pointer-driven rather than string-manipulation based.
- Compiled only when `HAVE_GFC_COMPLEX_10` is available.

## Integration Points
- Used by gfortran lowering for `UNPACK` on `COMPLEX(10)` arrays.
- Assumes the frontend/runtime contract has already ensured that `vector` contains at least as many elements as the number of true mask entries.
- In the array-field path, the caller is expected to provide a `field` descriptor conformable to `mask`.

## Risks
- The file does not locally verify `vector` length against the true-mask count or `field` extents against `mask`, so malformed descriptors can cause underrun/overrun behavior.
- Unsupported logical storage widths trigger `runtime_error`.
- Traversal correctness depends entirely on descriptor stride/extent consistency.

## Test/Build Signals
- Generated runtime source with no embedded tests.
- Build support depends on `HAVE_GFC_COMPLEX_10` and the standard libgfortran runtime types/helpers.
- The only explicit in-file diagnostic is for unsupported logical mask sizes; shape validation is largely delegated to callers or higher-level runtime contracts.
