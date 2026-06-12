# Research: sources/gcc/libgfortran/generated/norm2_r10.c

## Purpose
Implements the dimension-reducing `NORM2` intrinsic for `REAL(KIND=10)` arrays. It exports a single runtime entry point, `norm2_r10`, which returns the Euclidean norm along the requested dimension.

## Important APIs/data structures
The function works with `gfc_array_r10` source/result descriptors, `index_type` traversal metadata, and the standard libgfortran descriptor helpers for rank, extent, stride, and result-shape setup. Math calls are routed through `MATHFUNC`, which maps `fabs` and `sqrt` to long-double variants when `HAVE_FABSL` and `HAVE_SQRTL` are available.

## Control flow
`norm2_r10` validates `pdim`, computes the reduced-rank output shape, allocates or validates `retarray`, and then reduces one slice per output element. For each slice it uses a scaled sum-of-squares algorithm: `scale` tracks the largest absolute value seen so far, and `result` accumulates the normalized squared magnitudes. This avoids overflow and underflow compared with a naive sum of `x*x`. Empty reduced extents write zero. After the slice scan, the routine computes `scale * sqrt(result)` and stores it in the destination.

## Dependencies
Includes `libgfortran.h` and requires `HAVE_GFC_REAL_10 && HAVE_GFC_REAL_10 && HAVE_SQRTL && HAVE_FABSL`.

## Integration points
This symbol is part of libgfortran’s generated reduction runtime for extended-precision `NORM2`. It integrates with descriptor allocation, optional bounds checking, and front-end lowering of `NORM2(array, dim=...)`.

## Risks
A dormant `#if ! defined HAVE_BACK_ARG` wrapper encloses the only slice loop; if `HAVE_BACK_ARG` were ever defined here, the reduction body would be structurally wrong. Accuracy depends on the availability and correctness of long-double `fabs`/`sqrt`. Descriptor stride integrity remains important for non-contiguous sections.

## Test/build signals
The file has dimension validation, allocation logic, optional return-shape checks, and compile-time guards for math support. Important tests are very large and very small magnitudes, zero-only slices, empty reduced extents, and strided extended-precision arrays.
