# Research: sources/gcc/libgfortran/generated/maxloc1_8_m16.c

## Purpose
This file is the `m16` unsigned-storage specialization of `MAXLOC`, returning `INTEGER(8)` indices. It implements plain, array-masked, and scalar-masked reductions using `GFC_UINTEGER_16` comparisons.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_8_m16`, `mmaxloc1_8_m16`, `smaxloc1_8_m16`.
- Descriptor types: `gfc_array_m16` source, `gfc_array_i8` result, `gfc_array_l1` array mask.
- Descriptor/runtime helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Slice-local data: `GFC_UINTEGER_16 maxval`, `GFC_INTEGER_8 result`, and the per-dimension iteration arrays.

## Control Flow
- `maxloc1_8_m16` reduces across the requested dimension by building reduced extents and scanning each orthogonal slice using `GFC_UINTEGER_16` comparisons.
- The unmasked reducer starts from a zero-style sentinel when no infinity macro exists, then updates the 1-based result whenever a larger element appears, or an equal element appears with `back == true`.
- `mmaxloc1_8_m16` introduces logical mask normalization and shape validation, skipping masked-out elements entirely.
- `smaxloc1_8_m16` either delegates to the unmasked reducer or writes zeros into the reduced-shape result when the scalar mask is false.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Requires `HAVE_GFC_UINTEGER_16` and `HAVE_GFC_INTEGER_8`.
- Depends on libgfortran descriptor operations, allocation, mask conversion, and error-reporting facilities.

## Integration Points
- Serves lowered Fortran `MAXLOC` operations on `m16` source arrays with `INTEGER(8)` result kind.
- Interacts with the same descriptor ABI and reduced-rank result convention as neighboring specializations.
- The mask-specific entry points provide direct runtime support for both array and scalar `MASK=` expressions.

## Risks
- Availability is target-specific because `UINTEGER_16` support is not universal.
- All correctness around shapes and traversal depends on the descriptor contract being honored by callers.
- Generator-level issues would propagate to this and other `m*` variants together.

## Test/Build Signals
- `export_proto(...)` exposes the three runtime entry points.
- Preprocessor guards signal that this source participates only when the relevant kinds are supported.
- Runtime checks cover bad dimensions, destination shape mismatches, logical mask size validation, and mask extent equality under bounds checking; there is no source-local test code.
