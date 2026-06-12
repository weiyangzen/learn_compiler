# Research: sources/gcc/libgfortran/m4/minloc1s.m4

## Purpose
- Generates character `MINLOC` section reducers that return the position of the lexicographically smallest string in each reduced slice.

## Important APIs/Data Structures
- Uses `ifunction-s.m4` for section traversal and `compare_fcn` for ordering.
- Tracks `const atype_name *minval` and scalar integer `result`.
- Supports both masked and unmasked reductions, plus scalar-mask wrappers.

## Control Flow
- Initializes `minval` to `NULL` for unmasked slices and updates on better candidates.
- Masked slices only consider elements with true mask values and preserve zero when none are selected.
- `back` switches the comparison from strict to non-strict for tie handling.

## Dependencies
- Depends on the character section template, `iparm.m4`, and descriptor helpers from libgfortran.
- Uses the generated string comparison support surfaced by `ifunction-s.m4`.

## Integration Points
- Produces `generated/minloc1_*_s*.c` outputs.
- Mirrors `maxloc1s.m4` but reverses the comparison polarity.

## Risks
- Character mask handling inherits complexity from the shared template and can diverge from numeric `MINLOC` if templates evolve independently.
- Pointer-based winner tracking assumes the source strings remain addressable throughout reduction, which is true here but implicit.

## Test/Build Signals
- Sparse-mask character sections and duplicate minima with `back` toggles are good focused tests.
- Build success depends on correct character-kind support in the template stack.
