# Research: sources/gcc/libgfortran/generated/findloc1_i2.c

## Purpose
Implements the `FINDLOC` runtime for `INTEGER(2)` arrays when a `DIM` argument is present, returning a reduced-rank array of positions. It covers the unmasked case, full logical-array masking, and scalar logical masking.

## Important APIs/Data Structures
- `findloc1_i2`, `mfindloc1_i2`, `sfindloc1_i2`.
- `gfc_array_i2` for source data and `gfc_array_index_type` for the destination descriptor.
- `gfc_array_l1` for logical mask arrays.
- Shared descriptor and runtime helpers from `libgfortran.h`, especially stride/extent accessors and `xmallocarray`.

## Control Flow
The unmasked path derives the reduced result shape by removing the searched dimension, allocates or validates `retarray`, then iterates over all remaining coordinates using `count[]`. For each slice it linearly scans along the removed dimension, honoring `back` to reverse the scan direction. It stores a 1-based location on success and `0` otherwise.

The masked variant adds a parallel mask walk with byte-based logical strides after converting the mask base pointer to `GFC_LOGICAL_1`. The scalar-mask variant either reuses the unmasked logic or performs a standalone result allocation and zero-fill pass when the scalar mask is false.

## Dependencies
Requires `libgfortran.h`, `<assert.h>`, and the `HAVE_GFC_INTEGER_2` configuration guard. Runtime diagnostics and allocations use shared libgfortran helpers rather than local utilities.

## Integration Points
The file contributes kind-specific symbols to the libgfortran intrinsic ABI. Front-end lowering can target it directly for `INTEGER(2)` `FINDLOC` calls with `DIM`, and it interoperates with the common descriptor representation used throughout the runtime.

## Risks
The implementation is generated and highly repetitive, so bugs would likely be propagated across multiple kind specializations. Result allocation and zero-extent behavior are handled inside the routine, which means callers rely on exact descriptor conventions. Mask shape problems are caught only when bounds checking is enabled.

## Test/Build Signals
Presence of `export_proto(...)` shows these are public runtime hooks. The compile guard `HAVE_GFC_INTEGER_2` and the optional `compile_options.bounds_check` branches are the main observable build/test signals in this file.
