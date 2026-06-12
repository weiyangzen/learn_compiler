# Research: sources/gcc/libgfortran/generated/spread_r8.c

## Purpose
Implements the `SPREAD` intrinsic specialization for `GFC_REAL_8` inputs. It inserts a new destination dimension and replicates each double-precision source element or scalar across that dimension.

## Important APIs/data structures
The file defines `spread_r8` and `spread_scalar_r8`, using `gfc_array_r8` descriptors and `GFC_REAL_8` scalar values. It depends on descriptor macros for rank, extent, and stride, plus `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, and bounds-check validation.

## Control flow
The array path computes `rrank = srank + 1`, validates `along`, and either builds a fresh result descriptor or checks an existing one against expected extents. It then walks the source descriptor with explicit counters and writes `ncopies` repeated values at the inserted-dimension stride, while the scalar path handles a rank-1 repeated assignment case.

## Dependencies
Depends on `libgfortran.h` and `<string.h>`, with compilation gated by `HAVE_GFC_REAL_8`. The implementation shares all of its support contracts with the rest of the generated spread family.

## Integration points
This is the common double-precision real entry point for libgfortran’s `SPREAD` intrinsic. It integrates directly with lowered Fortran calls and the standard descriptor ABI.

## Risks
The manual traversal logic is sensitive to incorrect descriptor metadata, especially for noncontiguous sources or preallocated destinations. Runtime diagnostics cover rank and extent mismatches, but only as far as bounds checking is enabled.

## Test/build signals
The file follows the standard generated spread template, which is a positive consistency signal. No direct tests are present here, so verification must come from guarded builds and regression coverage for double-precision spread semantics.
