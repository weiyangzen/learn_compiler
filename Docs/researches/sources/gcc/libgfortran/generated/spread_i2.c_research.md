# Research: sources/gcc/libgfortran/generated/spread_i2.c

## Purpose
Implements the `SPREAD` intrinsic specialization for `GFC_INTEGER_2` sources. It expands a source array or scalar into a destination with one additional dimension filled by repeated 2-byte integer values.

## Important APIs/data structures
Defines `spread_i2` and `spread_scalar_i2`, both using `gfc_array_i2` descriptors and `GFC_INTEGER_2` scalar values. The implementation depends on descriptor rank/extent/stride helpers, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, and optional bounds-check validation.

## Control flow
The array path validates the insertion dimension and computes the output descriptor shape, allocating `ret` if needed. It then iterates over the source descriptor with explicit counters, writing `ncopies` copies of each element across the new dimension; the scalar helper validates a rank-1 destination and performs a straightforward repeated write loop.

## Dependencies
Depends on `libgfortran.h` and `<string.h>` and is compiled only when `HAVE_GFC_INTEGER_2` is enabled. No extra runtime helpers are introduced beyond the shared descriptor API.

## Integration points
This file is part of the generated `SPREAD` family used by libgfortran when lowering integer(kind=2) intrinsic calls. It shares its result-descriptor contract and loop structure with all other spread specializations.

## Risks
The logic is structurally simple but sensitive to descriptor correctness when the destination is preallocated or the source is noncontiguous. Invalid `along` values and zero-sized extents are explicitly handled, but only within the assumptions of the descriptor ABI.

## Test/build signals
The generated structure is a useful consistency signal across the family. There are no embedded tests, so expected validation comes from successful guarded builds and regression tests for array and scalar integer(kind=2) spread operations.
