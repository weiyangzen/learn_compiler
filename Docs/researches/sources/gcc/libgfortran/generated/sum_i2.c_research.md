# Research: sources/gcc/libgfortran/generated/sum_i2.c

## Purpose
Implements the `SUM` intrinsic specialization for the `gfc_array_m2` / `GFC_UINTEGER_2` runtime integer type. The generated file provides plain, array-masked, and scalar-masked entry points through `sum_i2`, `msum_i2`, and `ssum_i2`.

## Important APIs/Data Structures
- Main types are `gfc_array_m2`, `GFC_UINTEGER_2`, `gfc_array_l1`, and `index_type`.
- Shape and stride logic uses `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET`.
- Runtime helpers are `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `compile_options.bounds_check`, and `export_proto`.
- `count`, `extent`, `sstride`, `dstride`, and `mstride` encode the nested-loop state without hardcoding rank.

## Control Flow
- `sum_i2` checks the requested dimension, strips it from the result descriptor, allocates the return buffer if needed, and computes one sum per output coordinate by striding through the removed dimension.
- `msum_i2` either delegates to the plain routine when the mask is null or converts the logical descriptor to byte form and conditionally includes each source element.
- `ssum_i2` either reuses `sum_i2` for true/null masks or creates/validates the result descriptor and fills zeroes when the scalar mask is false.

## Dependencies
- Depends on `libgfortran.h` for descriptors, runtime memory allocation, bounds checking, and logical conversion.
- Compiles only when `HAVE_GFC_UINTEGER_2` is available; the doubled guard is generator-produced.
- `HAVE_BACK_ARG` changes the generated call/loop form for the plain reducer.

## Integration Points
- Frontend lowering for this integer-kind `SUM` resolves to these symbols.
- Preallocated return descriptors are validated through the shared libgfortran bounds-check path.
- The array-mask entry point is coupled to the runtime logical descriptor representation.

## Risks
- Accumulation is not widened beyond `GFC_UINTEGER_2`, so wraparound behavior is type-limited.
- The generic stride math assumes the incoming descriptors are internally consistent.
- Mask conversion accepts only the supported logical byte widths and aborts otherwise.

## Test/Build Signals
- Generated runtime implementation with no local tests.
- Requires `HAVE_GFC_UINTEGER_2` and a working libgfortran runtime environment.
- Runtime checks cover dimension validity, logical-mask size, return-rank mismatch, and optional extent conformance.
