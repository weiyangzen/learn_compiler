# Research: sources/gcc/libgfortran/m4/misc_specifics.m4

## Purpose
- Generates specific elemental Fortran wrappers for intrinsic cases not covered by the more generic `specific.m4` template.

## Important APIs/Data Structures
- Defines local GNU m4 `foreach` helpers to enumerate kind combinations.
- Emits elemental Fortran functions for `nint`, `char`, `len`, and `index` across selected integer, real, and character kinds.
- Includes `head.m4`, `config.h`, and `kinds.inc`.

## Control Flow
- All logic is m4-time enumeration: nested `foreach` loops emit one Fortran function body per supported kind combination.
- Preprocessor guards such as `HAVE_GFC_REAL_*` and `HAVE_GFC_INTEGER_*` prune unsupported specializations.
- There is no runtime branching beyond the intrinsic calls inside the emitted wrappers.

## Dependencies
- Depends on GNU m4, `head.m4`, and generated configuration headers such as `kinds.inc`.
- Assumes the Fortran frontend and runtime expose the named intrinsic procedures directly.

## Integration Points
- Feeds the generated-specifics portion of libgfortran’s build, complementing `specific.m4` and `specific2.m4`.
- The emitted functions provide named runtime entry points like `_gfortran_specific__nint_<ikind>_<rkind>`.

## Risks
- The enumerated kind lists are hard-coded, so support for new kinds requires manual edits here.
- Because this file emits Fortran source, failures can appear later in a different compiler stage than the C-oriented m4 templates.

## Test/Build Signals
- Successful generation and compilation of the emitted Fortran wrappers is the main build signal.
- Coverage should include at least one representative specialization from each emitted intrinsic family because the patterns are repeated mechanically.
