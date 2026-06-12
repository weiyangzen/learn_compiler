# Research: sources/gcc/libgfortran/generated/minloc0_8_r8.c

## Purpose
- This generated source implements full-array `MINLOC` for `REAL(8)` arrays and returns one-based coordinates as `INTEGER(8)`.
- The runtime ABI consists of `minloc0_8_r8`, `mminloc0_8_r8`, and `sminloc0_8_r8`.

## Important APIs/Data Structures
- `gfc_array_r8 *array` wraps `GFC_REAL_8` source data.
- `gfc_array_i8 *retarray` stores one coordinate per source dimension as `GFC_INTEGER_8`.
- The generator uses `count[]`, `extent[]`, `sstride[]`, and `mstride[]` to flatten multidimensional iteration.
- `GFC_REAL_8_INFINITY`, `GFC_REAL_8_HUGE`, and optional `GFC_REAL_8_QUIET_NAN` define the floating reduction’s initialization behavior.

## Control Flow
- The entry points validate rank, allocate or verify the destination descriptor, and return all zeros when any extent is empty.
- `minloc0_8_r8` performs the unmasked scan and uses `back` to decide whether equal minima overwrite earlier coordinates.
- `mminloc0_8_r8` adds logical array masking and retains a zero vector when nothing passes the mask.
- `sminloc0_8_r8` handles scalar logical masks via delegation or direct zero fill.

## Dependencies
- `libgfortran.h` is the core dependency for descriptors, runtime errors, allocation, floating sentinels, mask conversion, and export annotations.
- `<assert.h>` is included by the template.
- Compilation requires `HAVE_GFC_REAL_8 && HAVE_GFC_INTEGER_8`.

## Integration Points
- Lowered full-array `MINLOC` over `REAL(8)` values with 8-byte integer locations targets these symbols.
- The routines participate in libgfortran’s standard descriptor ABI and internal output allocation model.
- This file should stay behaviorally aligned with `minloc0_4_r8.c` and the rest of the generated numeric family.

## Risks
- The masked numeric `BACK` loop appears to advance only `base` in the inner scan, making mask/data desynchronization the main issue to investigate.
- Floating-point corner cases depend on target macro support and the runtime’s NaN conventions.
- Manual pointer arithmetic over arbitrary descriptor layouts is efficient but fragile under template mistakes.

## Test/Build Signals
- `export_proto` makes all three symbols runtime-visible.
- Important tests should cover NaNs, infinities, duplicate minima, array and scalar masks, and non-contiguous views.
- Because `REAL(8)` plus `INTEGER(8)` is a common configuration, regressions here are a high-signal indicator for the shared generator path.
