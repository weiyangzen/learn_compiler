# Research: sources/gcc/libgfortran/generated/minloc1_8_r16.c

## Purpose
This generated runtime source implements `MINLOC` for `REAL(16)` source arrays, returning `INTEGER(8)` locations along the reduced dimension. It contains the standard unmasked algorithm and both mask-handling entry points.

## Important APIs/data structures
- Exported entry points:
  - `minloc1_8_r16`
  - `mminloc1_8_r16`
  - `sminloc1_8_r16`
- Runtime types:
  - `gfc_array_r16`, `gfc_array_i8`, `gfc_array_l1`
- Shared helper mechanisms:
  - `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`
  - `GFC_DIMENSION_SET`, `xmallocarray`
  - `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`
  - `GFOR_POINTER_TO_L1`

## Control flow
- `minloc1_8_r16` reduces one dimension from the source descriptor after validating `DIM` and preparing destination shape metadata.
- It scans each retained slice, compares `REAL(16)` elements across the reduced axis, and writes the winning 1-based position as `INTEGER(8)`.
- `back` controls whether equal minima keep the first position or move to the last.
- Floating comparison initialization uses `GFC_REAL_16_INFINITY` or `GFC_REAL_16_HUGE`, with optional `GFC_REAL_16_QUIET_NAN` logic from the generated numeric template.
- `mminloc1_8_r16` adds array-mask traversal and mask extent checks under bounds checking; slices with no true mask element return `0`.
- `sminloc1_8_r16` delegates when the scalar mask is effectively true and otherwise fills the output array with zeroes.

## Dependencies
- Requires `HAVE_GFC_REAL_16` and `HAVE_GFC_INTEGER_8`.
- Depends on shared libgfortran descriptors, allocation, and runtime diagnostics.
- Optional logical-16 and quiet-NaN-related target macros influence behavior.

## Integration points
- Used by front-end-lowered `MINLOC` operations on quad-precision-style real arrays.
- Part of the broader generated `minloc1_8_*` family, with type-specific comparison macros swapped in by the generator.
- Hooks into common bounds-check infrastructure rather than carrying bespoke validation.

## Risks
- `REAL(16)` support is highly platform-dependent, so this implementation may be infrequently exercised.
- Floating-point NaN and ordering edge cases depend on the target’s macro configuration.
- The return kind remains `INTEGER(8)`, so extraordinarily large reduced dimensions rely on 64-bit index capacity.
- Mask-kind failures remain runtime fatal.

## Test/build signals
- Strong signals:
  - successful builds on targets exposing `HAVE_GFC_REAL_16`,
  - `MINLOC` behavior over `REAL(16)` arrays with tie and NaN cases,
  - array-mask and scalar-mask coverage,
  - bounds-check runs for result-shape and mask-conformance diagnostics.
