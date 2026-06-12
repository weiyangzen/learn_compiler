# Research: sources/gcc/libgfortran/m4/findloc0s.m4

## Purpose
`findloc0s.m4` specializes rank-preserving `FINDLOC` generation for character data. It defines string-aware signatures and comparison logic before including the shared implementation template.

## Important APIs/data structures
- Defines plain, masked, and scalar-mask headers for `findloc0_*`, `mfindloc0_*`, and `sfindloc0_*`.
- Sets `comparison` to a character comparison expression using either direct equality for kind 4 or string compare helpers via `ifelse(...)`.
- Sets `len_arg` to pass `len_array` and `len_value`.
- Sets `base_mult` to `len_array`, reflecting character storage stride in bytes/code units.

## Control flow
- The file contributes only M4 parameterization.
- `ifindloc0.m4` consumes these definitions to generate the actual multidimensional search implementation with string-length-aware stepping.

## Dependencies
- Includes `iparm.m4` and `ifindloc0.m4`.
- Generated code depends on string comparison helpers declared in `libgfortran.h`.

## Integration points
- Provides the character-specific front for the shared rank-preserving `FINDLOC` engine.
- Hidden length arguments connect Fortran character semantics to the generic descriptor traversal code.

## Risks
- Character comparison semantics depend on the exact `comparison` macro expansion and on `base_mult` matching physical element storage.
- Kind-1 and kind-4 character paths can diverge subtly if compare-helper expectations change.

## Test/build signals
- The presence of extra length parameters is a build signal that this template must match compiler-emitted call conventions for character intrinsics.
- Runtime coverage should include both default and char4 character kinds and masked/unmasked variants.
