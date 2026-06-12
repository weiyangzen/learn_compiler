# Research: sources/gcc/libgfortran/m4/maxloc1s.m4

## Purpose
- Generates character-section `MAXLOC` implementations that return the position of the lexicographically greatest string in each reduced slice.

## Important APIs/Data Structures
- Uses `ifunction-s.m4` for section traversal and `compare_fcn` for string comparison.
- Tracks `const atype_name *maxval` and a scalar integer `result`.
- Supports masked and unmasked section reductions plus scalar-mask wrappers.

## Control Flow
- Initializes `maxval` to `NULL` for unmasked slices and updates `result` whenever a better string is found.
- Masked slices begin with `result = 0` and only update after observing true mask elements.
- Tie-breaking honors `back` by choosing non-strict or strict comparison outcomes.

## Dependencies
- Depends on `ifunction-s.m4`, libgfortran descriptor helpers, and string comparison support for the character kind.
- Uses filename-derived type metadata from `iparm.m4`.

## Integration Points
- Expands into `generated/maxloc1_*_s*.c` files as the character analogue of numeric `maxloc1`.
- Shares the generic dimension-reduction descriptor handling from `ifunction-s.m4`.

## Risks
- String comparison semantics are centralized in `compare_fcn`, so any change there affects all character location intrinsics.
- Mask initialization sets `maxval = base` in one path; that assumes the first real comparison is guarded correctly by the mask.

## Test/Build Signals
- Tests should cover masked sections with no selected elements and duplicate strings with opposite `back` values.
- Build-time success depends on character-template expansion and the chosen return kind availability.
