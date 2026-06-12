# Research: sources/gcc/libgfortran/m4/minloc0.m4

## Purpose
- Generates whole-array `MINLOC` implementations that return the index vector of the minimum element.

## Important APIs/Data Structures
- Expands `FOREACH_FUNCTION`, `MASKED_FOREACH_FUNCTION`, and `SCALAR_FOREACH_FUNCTION` from `iforeach.m4`.
- Uses `atype_max` and `atype_inf` sentinels from `iparm.m4`.
- Supports the `back` argument to choose last-versus-first occurrence on ties.

## Control Flow
- Initializes destination indices and scans the array in element order, updating them whenever a smaller element is found.
- Empty extents return zero indices via the shared foreach template.
- Masked variants preserve zero results when no mask element is selected.

## Dependencies
- Depends on `iforeach.m4`, `iparm.m4`, `libgfortran.h`, and `assert.h`.
- Uses shared bounds-check helper routines for descriptor validation.

## Integration Points
- Regenerated into `generated/minloc0_*` runtime sources.
- Mirrors `maxloc0.m4` but reverses comparison direction and sentinels.

## Risks
- Tie behavior relies on `<=` versus `<` controlled by `back`; a small edit would change duplicate-resolution semantics.
- Empty and masked-empty behavior is shared with other location generators, so template regressions propagate broadly.

## Test/Build Signals
- Duplicate minima with opposite `back` settings and all-false masks are the main correctness signals.
- Build depends on the shared foreach template and the configured result/integer kinds.
