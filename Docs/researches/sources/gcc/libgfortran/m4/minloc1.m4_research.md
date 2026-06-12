# Research: sources/gcc/libgfortran/m4/minloc1.m4

## Purpose
- Generates `MINLOC` with a `DIM` argument, returning section-local positions of minima.

## Important APIs/Data Structures
- Built on `ifunction.m4` section-reduction macros.
- Uses a scalar `result` plus running `minval`, seeded from `atype_max` or `atype_inf`.
- Supports `back` and masked section processing.

## Control Flow
- Initializes each section with the first position, then updates `result` whenever a smaller element is seen.
- Masked sections use a `result2` first-selected-element fallback so all-false sections return zero.
- Duplicate handling changes with `back`, choosing first or last minimum.

## Dependencies
- Depends on `ifunction.m4`, `iparm.m4`, and libgfortran descriptor/runtime helpers.
- Includes `assert.h` in the generated C output.

## Integration Points
- Regenerated into `generated/minloc1_*` files for typed section reductions.
- Structural twin of `maxloc1.m4`, differing only in comparison direction and sentinels.

## Risks
- Off-by-one section indexing errors would be highly visible because results are 1-based positions.
- The masked-path fallback remains a subtle branch that is easy to miss in maintenance.

## Test/Build Signals
- Sectioned masked reductions and duplicate minima with toggled `back` are the strongest tests.
- Build relies on the generic section template and supported integer return kinds.
