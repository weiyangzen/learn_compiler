# Research: sources/gcc/libgfortran/generated/minloc0_8_r16.c

## Purpose
- This file is the generated full-array `MINLOC` specialization for `REAL(16)` inputs with `INTEGER(8)` coordinate results.
- It exposes `minloc0_8_r16`, `mminloc0_8_r16`, and `sminloc0_8_r16`.

## Important APIs/Data Structures
- `gfc_array_r16 *array` is the descriptor over `GFC_REAL_16` elements.
- `gfc_array_i8 *retarray` stores one-based coordinates as `GFC_INTEGER_8`.
- Descriptor metadata is read through `GFC_DESCRIPTOR_*`, while `count[]`, `extent[]`, `sstride[]`, and `mstride[]` hold iterator state.
- Initialization depends on `GFC_REAL_16_INFINITY`, `GFC_REAL_16_HUGE`, and optional `GFC_REAL_16_QUIET_NAN`.

## Control Flow
- Rank validation, lazy output allocation, optional bounds checking, and empty-extent zero fill are common setup steps.
- `minloc0_8_r16` performs the unmasked floating reduction and uses `back` to decide whether equal minima replace the existing answer.
- `mminloc0_8_r16` adds logical array masking and leaves the destination all zeros if no true mask element participates.
- `sminloc0_8_r16` handles scalar logical masks without scanning when the scalar is false.

## Dependencies
- `libgfortran.h` supplies the descriptor ABI, runtime helpers, floating-type sentinels, mask conversion, and export macros.
- `<assert.h>` is template residue.
- The specialization is built only when `HAVE_GFC_REAL_16 && HAVE_GFC_INTEGER_8` is true.

## Integration Points
- GCC’s Fortran lowering targets these symbols for `MINLOC` over `REAL(16)` arrays with 8-byte integer locations.
- The output allocation and descriptor reuse rules are standard libgfortran reduction behavior.
- This file should be analyzed alongside `minloc0_4_r16.c` because the source-side logic is the same apart from result element width.

## Risks
- The masked numeric `BACK` loop still appears to advance the data pointer without explicit mask progression in the same inner scan.
- Quad-precision implementations vary by target, so both compile coverage and runtime behavior can differ significantly.
- The compact pointer-rewind logic at dimension boundaries is difficult to validate mentally.

## Test/Build Signals
- `export_proto` makes the three helper symbols ABI-visible.
- Good tests should cover NaNs, infinities, `BACK` ties, masked no-hit cases, and non-contiguous sections.
- Because `REAL(16)` support is less universal, this file benefits from explicit targeted testing rather than relying on common-path coverage.
