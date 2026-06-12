# Research: sources/gcc/libgfortran/generated/minloc0_8_i8.c

## Purpose
- This generated file implements full-array `MINLOC` for `INTEGER(8)` source arrays with `INTEGER(8)` coordinate results.
- It exports `minloc0_8_i8`, `mminloc0_8_i8`, and `sminloc0_8_i8`.

## Important APIs/Data Structures
- `gfc_array_i8 *array` is the input descriptor over `GFC_INTEGER_8`.
- `gfc_array_i8 *retarray` is also the output descriptor, but its payload is a rank-1 coordinate vector rather than the original array shape.
- Descriptor metadata and the state arrays `count[]`, `extent[]`, `sstride[]`, and `mstride[]` implement the flattened multidimensional walk.
- Mask handling relies on `gfc_array_l1`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFOR_POINTER_TO_L1`.

## Control Flow
- The routines reject invalid rank, size the result descriptor on demand, and return zeros when any extent is empty.
- `minloc0_8_i8` scans for the smallest signed 8-byte integer value and uses `back` to choose whether equal minima replace earlier results.
- `mminloc0_8_i8` adds element-wise masking and preserves an all-zero result when the mask selects nothing.
- `sminloc0_8_i8` handles scalar logical masks with a direct wrapper.

## Dependencies
- `libgfortran.h` provides descriptors, runtime helpers, allocation, mask conversion, and symbol export support.
- `<assert.h>` is included by the template.
- Build guard: `HAVE_GFC_INTEGER_8 && HAVE_GFC_INTEGER_8`, which effectively means the 8-byte integer kind must exist for both source and result.

## Integration Points
- Compiler-lowered `MINLOC` over `INTEGER(8)` arrays with 8-byte integer results reaches these symbols.
- The file follows the same output-descriptor ownership rules as the rest of libgfortran’s intrinsic runtime.
- This is the signed-integer sibling of `minloc0_8_m8.c`, sharing traversal and mask mechanics.

## Risks
- The masked numeric `BACK` path shows the same apparent mask-progression gap seen elsewhere in the family.
- Sharing the same descriptor type for input and output increases the importance of respecting the caller’s separate descriptors correctly.
- Manual carry/rewind logic can hide subtle bugs when strides are negative or non-unit.

## Test/Build Signals
- `export_proto` exposes the three routines.
- Good tests should cover negative minima, equal minima under `BACK`, masked no-hit cases, and strided sections.
- Since 8-byte integers are common on modern targets, this file is a strong canary for the numeric `minloc0_8_*` generator path.
