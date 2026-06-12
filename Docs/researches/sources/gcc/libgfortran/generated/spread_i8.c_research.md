# Research: sources/gcc/libgfortran/generated/spread_i8.c

## Purpose
Implements the `SPREAD` intrinsic specialization for `GFC_INTEGER_8` inputs. It inserts a new dimension into the destination and replicates each 64-bit integer source element or scalar across that dimension.

## Important APIs/data structures
Defines `spread_i8` and `spread_scalar_i8`, both based on `gfc_array_i8` descriptors and `GFC_INTEGER_8` scalar values. The code uses descriptor helpers for rank, extent, and stride, plus `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, and bounds-check support.

## Control flow
The array path calculates the result rank as source rank plus one, validates `along`, and either allocates the destination or checks an existing descriptor for extent compatibility. It then walks the source descriptor with explicit counters and writes `ncopies` duplicates per element; the scalar path validates a rank-1 destination and fills it with repeated scalar writes.

## Dependencies
Depends on `libgfortran.h` and `<string.h>`, with compilation gated by `HAVE_GFC_INTEGER_8`. The implementation is otherwise self-contained within the generated source.

## Integration points
This file is the integer(kind=8) member of the generated libgfortran `SPREAD` family. It integrates directly with lowered intrinsic calls and the shared descriptor ABI.

## Risks
The main correctness hazards are descriptor mismatches, invalid insertion-dimension arguments, and subtle stride bugs when traversing noncontiguous arrays. Bounds checking helps on preallocated destinations but is optional at runtime.

## Test/build signals
The generated structure is consistent with neighboring spread files, which is a useful maintenance signal. There are no in-file tests, so validation must come from guarded builds and regression coverage for integer(kind=8) spread semantics.
