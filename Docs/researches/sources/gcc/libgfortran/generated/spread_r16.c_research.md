# Research: sources/gcc/libgfortran/generated/spread_r16.c

## Purpose
Implements the `SPREAD` intrinsic specialization for `GFC_REAL_16` sources. It creates a destination descriptor with one extra dimension and replicates each real(kind=16) element or scalar value across that dimension.

## Important APIs/data structures
Defines `spread_r16` and `spread_scalar_r16`, using `gfc_array_r16` descriptors and `GFC_REAL_16` scalar values. It relies on descriptor rank/extent/stride helpers, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, and optional validation under `compile_options.bounds_check`.

## Control flow
The main path checks the requested insertion dimension, computes result extents, and allocates or validates the destination descriptor. It then traverses the source with explicit counters and writes `ncopies` repeated values using the inserted-dimension stride; the scalar helper handles the one-dimensional repeated-fill case.

## Dependencies
Depends on `libgfortran.h` and `<string.h>`, and is compiled only when `HAVE_GFC_REAL_16` is available. No file-local helpers beyond the two entry points are present.

## Integration points
This is the real(kind=16) branch of the generated libgfortran `SPREAD` matrix, serving lowered intrinsic calls for this precision. It plugs into the same descriptor ABI and runtime diagnostics as the rest of the family.

## Risks
Portability is constrained by `HAVE_GFC_REAL_16`, and the counter-based traversal is sensitive to incorrect strides or extents on either source or destination descriptors. Preallocated result descriptors are especially worth validating under bounds-check configurations.

## Test/build signals
The implementation clearly follows the generated spread template rather than bespoke logic. There are no in-file tests, so the best signals are successful guarded compilation and runtime intrinsic tests covering real(kind=16) scalar and array spread operations.
