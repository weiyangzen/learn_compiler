# Research: sources/gcc/libgfortran/generated/minloc1_16_r4.c

## Purpose
This file is the `REAL(4)` implementation of `MINLOC` reduced along one dimension, returning `INTEGER(16)` positions for each remaining slice. It exports `minloc1_16_r4`, `mminloc1_16_r4`, and `sminloc1_16_r4`.

## Important APIs/data structures
- Source descriptor: `gfc_array_r4` with payload `const GFC_REAL_4 *`.
- Result descriptor: `gfc_array_i16`.
- Floating-point initialization uses `GFC_REAL_4_INFINITY` or `GFC_REAL_4_HUGE`.
- Optional `GFC_REAL_4_QUIET_NAN` support alters how the initial comparison candidate is chosen.

## Control flow
- `minloc1_16_r4` validates `DIM`, computes reduction length and stride, then derives a reduced-rank output descriptor omitting that dimension.
- It allocates the result array if absent and iterates slice-by-slice over the non-reduced dimensions.
- For each slice it establishes an initial minimum, then scans the reduced axis and records the 1-based location of the smallest value, or zero if the reduction extent is empty.
- `back` determines first-vs-last tie selection via `<` vs `<=`.
- `mminloc1_16_r4` adds mask filtering with the same slice traversal and zero result for fully masked-out slices.
- `sminloc1_16_r4` provides the scalar-mask shortcut path that either delegates or fills the reduced output with zeros.

## Dependencies
- `libgfortran.h` for descriptor metadata, allocation, runtime diagnostics, logical mask conversion, and export macros.
- `<assert.h>` from the generated template.

## Integration points
- Used widely for default single-precision real `MINLOC` reductions with 16-byte result kind.
- Compatible with descriptor-described strided sections and compiler-generated temporaries.
- Shares generator logic with `REAL(8)`, `REAL(10)`, `REAL(16)`, and `REAL(17)` siblings.

## Risks
- NaN bootstrap behavior depends on compile-time macro definitions, which can differ across targets or compiler modes.
- Floating-point comparison ordering near NaNs and signed zeros relies on the language/runtime comparison semantics encoded here.
- Pointer arithmetic over strided sections remains a common source of subtle bugs.

## Test/build signals
- Compiled only when `HAVE_GFC_REAL_4` and `HAVE_GFC_INTEGER_16` are set.
- High-signal tests include NaN slices, equal minima, masked-out slices, scalar false mask paths, and non-unit source strides.
- Bounds-check-enabled runs can validate output descriptor reuse correctness.
