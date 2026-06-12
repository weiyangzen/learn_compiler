# Research: sources/gcc/libgfortran/m4/maxloc1.m4

## Purpose
- Generates `MAXLOC` implementations with a `DIM` argument, returning the position of the maximum element within each reduced section.

## Important APIs/Data Structures
- Built on `ifunction.m4` through `ARRAY_FUNCTION`, `MASKED_ARRAY_FUNCTION`, and `SCALAR_ARRAY_FUNCTION`.
- Uses a scalar `result` of the chosen return integer kind and a running `maxval`.
- Supports `back` for duplicate tie-breaking.

## Control Flow
- Each reduced section initializes `result` to the first position and scans the section element by element.
- With masks, the code keeps a `result2` fallback for the first true mask entry so all-false masks still yield zero.
- Updates use `>=` or `>` depending on `back`, mirroring full-array `MAXLOC` semantics within each section.

## Dependencies
- Depends on `ifunction.m4` for descriptor allocation and section traversal and on `iparm.m4` for limits and type names.
- Uses `assert.h` in the generated C file.

## Integration Points
- Regenerated into `generated/maxloc1_*` sources that implement `MAXLOC(array, dim, ...)`.
- Mirrors the structure of `minloc1.m4` and the section-reduction framework shared with `maxval`/`sum`.

## Risks
- Section-local indexing starts from one in the generated result; off-by-one mistakes would be user-visible immediately.
- The masked path’s `result2` fallback is a subtle branch that can break only all-false sections if modified incorrectly.

## Test/Build Signals
- Sectioned reductions with duplicate maxima and all-false masks are the strongest targeted tests.
- Build depends on generic reduction template expansion and the configured integer return kinds.
