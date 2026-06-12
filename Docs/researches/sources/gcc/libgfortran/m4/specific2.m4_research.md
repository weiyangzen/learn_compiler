# Research: sources/gcc/libgfortran/m4/specific2.m4

## Purpose
- Generates elemental Fortran wrapper functions for two-argument specific intrinsic procedures.

## Important APIs/Data Structures
- Derives argument kind/type metadata from the filename, similar to `specific.m4`.
- Defines `function_name` and a kind suffix helper `Q` used for math-function feature tests.
- Includes `head.m4`, `config.h`, `kinds.inc`, and `c99_protos.inc`.

## Control Flow
- m4-time logic emits one elemental two-argument wrapper per input file, with CPP guards for supported kinds and, for `atan2`, math-function availability.
- The generated function body simply returns `name(p1, p2)`.

## Dependencies
- Depends on GNU m4, configuration headers, and consistent naming of the input `.f90` templates.
- Uses `HAVE_GFC_*` guards and optional `HAVE_ATAN2*` checks for floating kinds.

## Integration Points
- Supplies libgfortran-specific wrappers for binary intrinsics that are not produced by the one-argument `specific.m4` path.
- Works alongside `specific.m4` and `misc_specifics.m4` in the specific-intrinsic generation pipeline.

## Risks
- The metadata logic is more compact than `specific.m4`, so special cases are easier to overlook when new binary specifics are added.
- Feature-guard mismatches would show up only on targets lacking some math entry points.

## Test/Build Signals
- Successful generation and compilation of representative binary wrappers, especially `atan2`, are the main signals.
- Cross-kind build coverage is useful because the file’s behavior varies mostly through m4 and preprocessor guards.
