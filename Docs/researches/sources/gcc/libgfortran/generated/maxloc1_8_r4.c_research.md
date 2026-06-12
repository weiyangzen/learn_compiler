# Research: sources/gcc/libgfortran/generated/maxloc1_8_r4.c

## Purpose
This file provides the `REAL(4)` source specialization of libgfortran’s generated `MAXLOC` helper, returning `INTEGER(8)` indices. It supports unmasked reductions plus array-mask and scalar-mask forms.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_8_r4`, `mmaxloc1_8_r4`, `smaxloc1_8_r4`.
- Descriptors: `gfc_array_r4` source, `gfc_array_i8` result, `gfc_array_l1` array mask.
- Shared descriptor/runtime helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Slice-local floating-point state: `GFC_REAL_4 maxval`, `GFC_INTEGER_8 result`, plus the multi-dimensional iteration arrays.

## Control Flow
- `maxloc1_8_r4` validates `DIM`, allocates or verifies the reduced result descriptor, and scans each slice using stride-aware pointer arithmetic.
- It initializes the maximum from negative infinity or `-HUGE`, then updates the winning 1-based index for larger values, or equal values when `back` requests last-match behavior.
- `mmaxloc1_8_r4` handles null-mask delegation, logical mask normalization, optional mask/source extent checks, and masked-only comparisons.
- `smaxloc1_8_r4` bypasses the source scan entirely when the scalar mask is false and instead writes zero results across the reduced output.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Guarded by `HAVE_GFC_REAL_4` and `HAVE_GFC_INTEGER_8`.
- Depends on libgfortran descriptor accessors, allocation helpers, mask conversion support, and runtime diagnostics.

## Integration Points
- Called by compiler-lowered Fortran `MAXLOC` on `REAL(4)` arrays with 8-byte location results.
- Shares the standard MAXLOC ABI contract: reduced-rank output descriptor, 1-based indices, and separate helpers for array and scalar masks.
- Hooks into runtime bounds-checking via `compile_options.bounds_check`.

## Risks
- Floating-point edge behavior depends on target support for infinity and quiet NaN macros.
- The implementation normalizes non-positive extents to zero, so incorrect descriptors can quietly turn reductions into empty results.
- As generated code, behavioral changes should be validated across the other real-kind files too.

## Test/Build Signals
- Entry points are exported with `export_proto(...)`.
- The file is only compiled when both the source real kind and 8-byte integer kind are supported.
- Runtime checks cover bad dimensions, destination rank/extents, logical mask size, and mask/source shape agreement, but there is no in-file test coverage.
