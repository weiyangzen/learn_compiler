# Research: sources/gcc/libgfortran/generated/maxloc0_16_r10.c

## Purpose
This generated runtime file implements `MAXLOC` for `REAL(10)` arrays and returns `INTEGER(16)` coordinates. It supports unmasked scans, array-valued logical masks, and scalar logical masks.

## Important APIs/Data Structures
- `maxloc0_16_r10`, `mmaxloc0_16_r10`, `smaxloc0_16_r10`.
- `gfc_array_r10` source descriptors and `gfc_array_i16` result descriptors.
- `gfc_array_l1` mask descriptors after storage normalization.
- Type-specific macros such as `GFC_REAL_10_INFINITY`, `GFC_REAL_10_HUGE`, and optionally `GFC_REAL_10_QUIET_NAN`.

## Control Flow
- Validates rank and allocates a result vector sized to the source rank if the caller did not provide storage.
- Computes source extents/strides and immediately returns zeros for empty dimensions.
- The unmasked implementation initializes result coordinates to ones, seeds `maxval` with negative infinity or negative huge, and optionally performs a `QUIET_NAN`-aware bootstrap before entering the normal comparison loop.
- `back` selects whether equal maxima replace the stored location.
- The masked implementation delegates when `mask == NULL`; otherwise it normalizes mask storage, starts with zero coordinates, and only updates when the mask entry is true.
- The scalar-mask wrapper forwards or zero-fills based solely on the scalar logical value.

## Dependencies
- `libgfortran.h`, `<assert.h>`, `runtime_error`, `xmallocarray`, bounds helpers, and logical-mask normalization helpers.

## Integration Points
- Used for compiler-generated `MAXLOC` on extended-precision `REAL(10)` arrays.
- Shares the generated numeric traversal template with the other real-kind and integer-kind specializations.

## Risks
- `REAL(10)` availability is platform-dependent, so this unit may be compiled out on many targets.
- NaN-sensitive bootstrap behavior is controlled by target macros and can vary across platforms.
- Bounds and mask conformance checks depend on runtime bounds-check settings.
- Generated duplication increases maintenance cost if semantics change.

## Test/Build Signals
- Compiled only when `HAVE_GFC_REAL_10` and `HAVE_GFC_INTEGER_16` are defined.
- No file-local tests exist; expected validation comes from libgfortran floating `MAXLOC` regressions, especially NaN, mask, and `back` cases.
