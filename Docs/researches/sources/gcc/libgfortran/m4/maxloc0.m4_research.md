# Research: sources/gcc/libgfortran/m4/maxloc0.m4

## Purpose
- Generates `MAXLOC` implementations that return a full index vector locating the maximum element in an array.

## Important APIs/Data Structures
- Includes `iparm.m4` and `iforeach.m4`, then expands `FOREACH_FUNCTION`, `MASKED_FOREACH_FUNCTION`, and `SCALAR_FOREACH_FUNCTION`.
- Uses `atype_min`/`atype_inf` from `iparm.m4` to seed the running maximum according to type family.
- Supports the optional `back` argument to control tie-breaking toward the last occurrence.

## Control Flow
- Unmasked traversal initializes the destination indices to one and updates them whenever a new best element is found.
- For empty extents the shared template writes zeros and returns.
- Masked variants treat the first selected element specially so the result stays zero when no mask element is true.

## Dependencies
- Depends on `iforeach.m4` traversal macros, `assert.h`, and libgfortran descriptor helpers.
- Uses type constants and symbol naming derived from `iparm.m4`.

## Integration Points
- Regenerated into per-type `generated/maxloc0_*` sources used by the runtime implementation of `MAXLOC` without `DIM`.
- Shares the traversal core with the `MINLOC` family through `iforeach.m4`.

## Risks
- Empty and fully masked cases rely on destination-zero conventions established in the shared template; changing that contract affects user-visible semantics.
- Tie-breaking logic depends on `back` and the use of `>=` versus `>`, so small edits can change results only on duplicates.

## Test/Build Signals
- Duplicate-value tests with `back=.true.` and `back=.false.` are the clearest semantic signal for this file.
- Build output is gated by per-type `HAVE_GFC_*` macros and the generic `iforeach` generator path.
