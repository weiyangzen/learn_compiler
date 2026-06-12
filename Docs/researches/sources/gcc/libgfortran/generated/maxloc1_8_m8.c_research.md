# Research: sources/gcc/libgfortran/generated/maxloc1_8_m8.c

## Purpose
This generated runtime file handles `MAXLOC` over `gfc_array_m8` / `GFC_UINTEGER_8` inputs, returning `INTEGER(8)` indices. It exposes the usual plain reducer, array-mask reducer, and scalar-mask wrapper.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_8_m8`, `mmaxloc1_8_m8`, `smaxloc1_8_m8`.
- Descriptors: `gfc_array_m8` source, `gfc_array_i8` result, `gfc_array_l1` array mask.
- Descriptor helpers/macros: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`.
- Runtime helpers: `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Iteration state: `count[]`, `extent[]`, `sstride[]`, `dstride[]`, `mstride[]`, `GFC_UINTEGER_8 maxval`, `GFC_INTEGER_8 result`.

## Control Flow
- `maxloc1_8_m8` validates the requested dimension, computes the reduced extents, allocates or validates the destination descriptor, and scans each slice of unsigned 8-byte elements.
- The slice scan updates the winning index on `>` comparisons, or on `>=` comparisons when `back` is enabled.
- `mmaxloc1_8_m8` adds logical mask conversion and shape validation, then restricts the reduction to true-mask elements.
- `smaxloc1_8_m8` either delegates to the plain reducer or fills the destination with zeros when a false scalar mask suppresses all source participation.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Enabled under `HAVE_GFC_UINTEGER_8` and `HAVE_GFC_INTEGER_8`.
- Depends on libgfortran descriptor metadata, allocation, runtime errors, and mask conversion helpers.

## Integration Points
- Used for compiler-lowered `MAXLOC` calls on `m8` storage with 8-byte result indices.
- Works with both scalar and array `MASK=` forms through dedicated exported wrappers.
- The file follows the same reduced-rank result shape convention as the rest of the MAXLOC runtime family.

## Risks
- All-zero or tied unsigned slices rely on the template’s initial sentinel/result conventions, so subtle semantics changes should be validated across all `m*` variants together.
- The runtime only validates shape-level invariants; invalid base addresses or corrupt strides remain hazardous.
- Template duplication means maintenance errors can spread broadly across kind-specific files.

## Test/Build Signals
- `export_proto(...)` exposes all three symbols as runtime entry points.
- Feature guards restrict compilation to targets with the necessary unsigned and signed 8-byte kinds.
- The file includes dimension, result-shape, logical mask size, and mask extent checks, but no self-contained tests.
