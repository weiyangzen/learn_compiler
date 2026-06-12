# Research: sources/gcc/libgfortran/generated/minloc1_8_r10.c

## Purpose
This file provides the generated libgfortran `MINLOC` implementation for `REAL(10)` source arrays with `INTEGER(8)` location results. It supports plain reductions and the two mask forms used by the Fortran intrinsic API.

## Important APIs/data structures
- Exported symbols:
  - `minloc1_8_r10`
  - `mminloc1_8_r10`
  - `sminloc1_8_r10`
- Descriptor types:
  - `gfc_array_r10`, `gfc_array_i8`, `gfc_array_l1`
- Shared helpers:
  - descriptor rank/extent/stride accessors
  - `GFC_DIMENSION_SET`, `xmallocarray`
  - `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`
  - `GFOR_POINTER_TO_L1`

## Control flow
- `minloc1_8_r10` validates the requested dimension, calculates the reduced-axis length/stride, and ensures the destination descriptor has rank one less than the source.
- It iterates through all retained-dimension slices and scans the `REAL(10)` values along the reduced axis to compute a 1-based minimum location.
- `back` flips tie policy between first and last minimum occurrence.
- Initial comparison state comes from `GFC_REAL_10_INFINITY` or `GFC_REAL_10_HUGE`. If `GFC_REAL_10_QUIET_NAN` is defined, the scan performs an early candidate capture that affects NaN/tie behavior.
- `mminloc1_8_r10` adds a conforming logical mask traversal and returns zero when a slice has no true mask entries.
- `sminloc1_8_r10` either forwards to the unmasked path or constructs the correctly shaped zero-filled result for a false scalar mask.

## Dependencies
- Compile-time gates: `HAVE_GFC_REAL_10` and `HAVE_GFC_INTEGER_8`.
- Shared descriptor ABI and runtime support from libgfortran.
- Optional `REAL(10)` sentinel and quiet-NaN macros.
- Optional logical-16 support for mask normalization.

## Integration points
- Reached from lowered `MINLOC` calls over extended-precision `REAL(10)` arrays.
- Shares the numeric generator template with integer and other real specializations, but its floating-point comparison path is especially sensitive to NaN-related macros.
- Participates in common bounds-check and allocation infrastructure.

## Risks
- `REAL(10)` availability is target-dependent and often platform-specific, so this path may see limited build and test coverage.
- Floating-point NaN semantics depend on target macros and the generated comparison strategy.
- False scalar masks and all-false array masks yield zero indices, which callers must interpret correctly.
- Non-contiguous descriptors depend entirely on correct stride metadata.

## Test/build signals
- Relevant signals include:
  - builds on targets with `HAVE_GFC_REAL_10`,
  - `MINLOC` tests over extended-precision arrays,
  - NaN/tie cases with and without `BACK=.true.`,
  - mask coverage for empty selections,
  - bounds-check diagnostics on result and mask descriptors.
