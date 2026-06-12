# Research: sources/gcc/libgfortran/generated/minloc1_16_r16.c

## Purpose
This generated file provides the `REAL(16)` instantiation of dimension-reducing `MINLOC`, returning `INTEGER(16)` index results. It exports `minloc1_16_r16`, `mminloc1_16_r16`, and `sminloc1_16_r16`.

## Important APIs/data structures
- `gfc_array_r16` / `const GFC_REAL_16 *` represent the source array.
- `gfc_array_i16` stores the reduced-rank result indices.
- Reduction state is encoded in descriptor-derived extent and stride arrays plus optional mask byte strides.
- `GFC_REAL_16_INFINITY`, `GFC_REAL_16_HUGE`, and optionally `GFC_REAL_16_QUIET_NAN` drive minimum initialization and NaN-aware startup.

## Control flow
- `minloc1_16_r16` validates the requested dimension, derives the reduced output shape, and allocates destination storage when needed.
- It scans every slice along the chosen reduction dimension, storing a 1-based minimum position or zero when the reduction extent is empty.
- The first pass may stop early after finding an initial comparable value when the NaN-support macro is present; subsequent passes use `<=` or `<` based on `back`.
- `mminloc1_16_r16` adds a logical array mask, requiring both mask truth and comparison success before updating the result.
- `sminloc1_16_r16` serves as the scalar-mask shortcut, either delegating or returning a zero-filled result shape.

## Dependencies
- `libgfortran.h` for descriptors, allocation, diagnostics, mask normalization, and export helpers.
- `<assert.h>` from the generated template.

## Integration points
- Supports Fortran `MINLOC` over quad-precision real arrays when the target runtime exposes `REAL(16)`.
- Shares the common generated numeric reducer structure used across integer and real kinds.
- Operates on descriptor-described array sections, not only contiguous arrays.

## Risks
- `REAL(16)` availability and semantics vary by platform, so this instantiation may expose target-specific behavior.
- NaN handling depends on compile-time macro availability and therefore can vary across builds.
- The generated pointer-walking loops are compact but nontrivial to audit for subtle stride/extent issues.

## Test/build signals
- Build requires `HAVE_GFC_REAL_16` and `HAVE_GFC_INTEGER_16`.
- High-value tests include NaN presence, repeated equal minima, all-false masks, scalar false masks, and invalid return-shape reuse under bounds checking.
- Negative runtime diagnostics for invalid `DIM` and funny-sized logical arrays are explicit.
