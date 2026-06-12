# Research: sources/gcc/libgfortran/generated/spread_c10.c

## Purpose
Implements the `SPREAD` intrinsic specialization for `GFC_COMPLEX_10` arrays and scalars. It inserts a new dimension of length `ncopies` at `along`, replicating each source element or a scalar source across that dimension.

## Important APIs/data structures
The file defines `spread_c10` for array sources and `spread_scalar_c10` for scalar sources, both using `gfc_array_c10` descriptors for the destination and array input. It depends on descriptor rank/extent/stride macros, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `compile_options.bounds_check`, and `libgfortran.h`; `<string.h>` is included but not actively used in the shown logic.

## Control flow
`spread_c10` computes the result rank as `source rank + 1`, validates `along`, optionally allocates and populates the destination descriptor, and then traverses the source descriptor with explicit counters while writing `ncopies` duplicates of each element separated by the inserted-dimension stride. `spread_scalar_c10` is a simpler one-dimensional path that validates rank/dimension, allocates if needed, and repeats a single scalar value across the destination.

## Dependencies
Depends on `libgfortran.h` for descriptor support and is compiled only when `HAVE_GFC_COMPLEX_10` is true. The implementation also consults `compile_options.bounds_check` when a preallocated destination descriptor is supplied.

## Integration points
This file is the complex(kind=10) member of libgfortran’s generated `SPREAD` family. It is used by lowered Fortran `SPREAD` calls for both array and scalar complex(kind=10) operands.

## Risks
Incorrect `along` values and rank mismatches are handled by runtime diagnostics, but the manual counter/stride traversal remains sensitive to malformed descriptors. Zero-sized extents are treated as early returns, so corner-case semantics depend on the caller providing consistent descriptors and copy counts.

## Test/build signals
The source follows the standard generated spread template, which is the main structural confidence signal. There are no in-file tests, so evidence must come from guarded builds and intrinsic regression tests covering inserted-dimension placement, scalar spread, and noncontiguous complex(kind=10) arrays.
