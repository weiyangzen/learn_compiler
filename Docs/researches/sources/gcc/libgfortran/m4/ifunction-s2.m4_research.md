# Research: sources/gcc/libgfortran/m4/ifunction-s2.m4

## Purpose
- Provides the character-to-character variant of the section-reduction template, used when both traversal and destination handling must scale by string length.

## Important APIs/Data Structures
- Exposes the same macro surface as `ifunction-s.m4`: `START_ARRAY_FUNCTION`, `ARRAY_FUNCTION`, `MASKED_ARRAY_FUNCTION`, and related setup/finish helpers.
- Uses `compare_fcn` for string ordering and multiplies both source and destination strides by `string_len`.
- Tracks destination allocation size as descriptor stride times extent times string length.

## Control Flow
- Sets up rank-reduced result descriptors, then iterates through each slice of the character source array while presenting `src`, `delta`, `len`, and `dest` to the reduction body.
- Masked variants add mask normalization and keep mask deltas synchronized with source traversal.
- Empty extents short-circuit before entering the reduction loops.

## Dependencies
- Depends on `iparm.m4` metadata, `assert.h`, descriptor helpers, and the character comparison support functions visible to generated C.
- Assumes caller-provided expansion bodies handle string result initialization and copying semantics correctly.

## Integration Points
- Used by character-valued reductions such as `maxval1s`, `minval1s`, and similar string-returning generated routines.
- Participates in the `regenerate.sh` m4 pipeline that emits concrete `generated/*.c` files.

## Risks
- Because destination strides are scaled by `string_len`, mistakes here would miscompute writes rather than just reads.
- The masked code path duplicates most of the descriptor setup logic, increasing maintenance risk when descriptor conventions change.
- String sentinel initialization is left to expansion bodies, so incorrect callers can silently generate invalid empty-slice semantics.

## Test/Build Signals
- The presence of runtime rank/extent checks and `bounds_ifunction_return` calls is a strong signal that generated consumers are expected to be validated during libgfortran testing.
- Build-time success requires GNU m4, the libgfortran descriptor ABI, and successful compilation of the emitted character-copying code.
