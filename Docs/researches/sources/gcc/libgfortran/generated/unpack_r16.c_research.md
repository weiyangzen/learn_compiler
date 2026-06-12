# Research: sources/gcc/libgfortran/generated/unpack_r16.c

## Purpose
Implements `UNPACK` for `REAL(16)` arrays inside libgfortran. The result shape mirrors the logical mask, with true positions drawn from a linear vector and false positions drawn from either a scalar or array fallback.

## Important APIs/Data Structures
- Core types are `gfc_array_r16`, `GFC_REAL_16`, `gfc_array_l1`, `GFC_LOGICAL_1`, and `index_type`.
- Descriptor helpers are `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime support comes from `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.
- Traversal state is kept in `count`, `extent`, `rstride`, `fstride`, `mstride`, and `vstride0`.

## Control Flow
- `unpack0_r16` loads the scalar fallback, converts the logical mask descriptor into byte-oriented addressing, allocates `ret` from mask metadata if needed, and emits result elements by selecting between the next vector value and the scalar fallback.
- `unpack1_r16` uses the same traversal but pulls false positions from the `field` array.
- Lower-dimension counters are rewound whenever an extent is exhausted, allowing one generic loop nest to serve any rank.

## Dependencies
- Depends on `libgfortran.h` for descriptor metadata, allocation, and logical conversion.
- Includes `<string.h>` as part of the generated file template.
- Compilation is gated by `HAVE_GFC_REAL_16`.

## Integration Points
- Called by gfortran-generated `UNPACK` lowering for `REAL(16)`.
- Shares the libgfortran descriptor ABI for return allocation and traversal.
- Relies on higher layers to provide a correctly sized vector and a conformable array field when needed.

## Risks
- The file does not locally verify vector length against the count of true mask entries.
- No explicit bounds-check hook verifies field/mask shape equality.
- Incorrect descriptor metadata would compromise memory access and traversal order.

## Test/Build Signals
- Generated runtime implementation with no file-local tests.
- Build support depends on `HAVE_GFC_REAL_16` and the standard libgfortran runtime environment.
- Runtime diagnostics are explicit for unsupported logical widths but not for all semantic mismatches.
