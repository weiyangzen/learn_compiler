# Research: sources/gcc/libgfortran/m4/findloc1s.m4

## Purpose
`findloc1s.m4` provides the character-data specialization for reduced-rank `FINDLOC` with a `DIM` argument. It adapts the shared slice-search engine to string comparison and character storage width.

## Important APIs/data structures
- Defines character-aware headers for plain, masked, and scalar-mask variants of `findloc1_*`.
- Supplies `comparison` through `ifelse(...)` so kind-4 and byte-character comparisons are handled appropriately.
- Passes hidden length arguments through `len_arg` and multiplies storage stepping with `base_mult = len_array`.

## Control flow
- The file is pure M4 setup.
- `ifindloc1.m4` consumes these parameters to generate the real reduced-rank search loops and result allocation logic.

## Dependencies
- Includes `iparm.m4` and `ifindloc1.m4`.
- Generated code depends on character comparison helpers and descriptor macros from runtime headers.

## Integration points
- Connects Fortran character calling conventions to the general `FINDLOC(DIM=...)` engine.
- Must remain synchronized with both compiler-generated hidden lengths and the common `ifindloc1` template.

## Risks
- Character element width is encoded indirectly through `base_mult`; any mismatch with actual descriptor element layout would skew pointer stepping.
- The distinction between kind-1 and kind-4 character comparison is compactly expressed and easy to break during refactors.

## Test/build signals
- Build validation should ensure generated character-specific signatures match declaration sites.
- Runtime tests should cover masked and scalar-mask character searches across multiple dimensions.
