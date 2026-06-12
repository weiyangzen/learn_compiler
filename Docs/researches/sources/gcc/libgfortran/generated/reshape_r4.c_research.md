# Research: sources/gcc/libgfortran/generated/reshape_r4.c

## Purpose
Provides the libgfortran `RESHAPE` implementation for `GFC_REAL_4` arrays. It reshapes single-precision real data according to a shape vector and optional order/pad arguments.

## Important APIs/data structures
Exports `reshape_r4` and uses `gfc_array_r4` descriptors for the element arrays. The one-dimensional `shape_type` carries `shape` and `order`, and the code depends on descriptor rank/extent/stride macros, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `reshape_packed`, and `compile_options.bounds_check`.

## Control flow
The function parses the requested extents from `shape`, verifies that the destination rank matches, and allocates the return array when the caller provides only a descriptor shell. It performs runtime validation when bounds checking is enabled, attempts a packed contiguous copy, and otherwise walks the result and source/pad descriptors manually with per-dimension counters.

## Dependencies
Depends on `libgfortran.h` and is guarded by `HAVE_GFC_REAL_4`. It uses only the standard libgfortran descriptor and allocation helpers.

## Integration points
This is the single-precision real member of the generated reshape family, wired into the Fortran intrinsic lowering path for `RESHAPE`. It shares helper contracts with the generic packed-copy path and the descriptor-based array runtime.

## Risks
Incorrectly formed descriptors can break both the fast path and the manual traversal path. User-visible failure modes are rank mismatches, bad order vectors, and insufficient source data without a usable pad array.

## Test/build signals
The file is obviously template-generated and aligned with neighboring reshape implementations. No direct test hooks exist here, so signal comes from libgfortran runtime coverage for `RESHAPE` on real(kind=4) arrays with contiguous and strided layouts.
