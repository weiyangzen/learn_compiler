# Research: sources/gcc/libgfortran/m4/findloc2s.m4

## Purpose
`findloc2s.m4` generates the scalar-result `FINDLOC` variant for character arrays, returning a single index along a rank-1 input. It parameterizes the one-dimensional shared template `ifindloc2.m4`.

## Important APIs/data structures
- Defines headers for:
  - `findloc2_<atype_code>`
  - `mfindloc2_<atype_code>`
  - `sfindloc2_<atype_code>`
- Character-aware `comparison` expression via `ifelse(...)`.
- Hidden length plumbing with `len_arg = len_array, len_value`.
- `base_mult = len_array` for character storage stepping.

## Control flow
- The file itself only sets M4 variables and includes `ifindloc2.m4`.
- The included template emits forward/backward one-dimensional search loops with optional array or scalar masks.

## Dependencies
- Includes `iparm.m4` and `ifindloc2.m4`.
- Generated code relies on runtime character helpers and descriptor macros.

## Integration points
- Provides the character specialization of scalar `FINDLOC`, complementing the non-character version that would be generated from other parameter files.
- The naming and hidden-length conventions must match the rest of the intrinsic call chain.

## Risks
- One-dimensional character search is simple conceptually, but pointer stepping still depends on correct `base_mult`.
- Scalar-mask forwarding can hide bugs if tests only cover the plain or array-mask variants.

## Test/build signals
- Runtime tests should cover `BACK=.TRUE.`, scalar masks, and zero-length extents for character arrays.
- Build-time consistency depends on `ifindloc2.m4` seeing the expected type variables from `iparm.m4`.
