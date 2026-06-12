# Research: sources/gcc/libgfortran/m4/maxloc0s.m4

## Purpose
- Generates the character-array `MAXLOC` variant that returns the index vector of the lexicographically greatest string element.

## Important APIs/Data Structures
- Includes `iforeach-s.m4` and uses `compare_fcn` to compare string elements by character kind and length.
- Tracks `const atype_name *maxval` instead of copying string payloads.
- Expands unmasked, masked, and scalar-mask `MAXLOC` variants.

## Control Flow
- Initializes `maxval` to `NULL` and selects the first candidate encountered.
- Subsequent updates compare the current element against `maxval`, with `back` choosing `>=` or `>`-equivalent string comparison semantics.
- Whenever a new winner is found, the destination index vector is rewritten from the shared count state.

## Dependencies
- Depends on the character-aware foreach template and the string comparison helper selected there.
- Uses `libgfortran.h`, `stdlib.h`, `string.h`, `assert.h`, and `limits.h` in the generated C prologue.

## Integration Points
- Produces the `generated/maxloc0_*_s*.c` family for character kinds.
- Shares overall location-reduction structure with numeric `maxloc0`, but swaps value comparisons for string comparisons.

## Risks
- Pointer-based tracking assumes source strings stay stable throughout traversal; that is safe here but couples semantics tightly to in-place descriptor storage.
- Character collation is byte/word comparison based, so any future locale-sensitive expectations would not be met.

## Test/Build Signals
- Character duplicate and tie-breaking cases are the primary correctness signal, especially with differing string lengths passed through `len`.
- Build success depends on the availability of the string-aware foreach template and comparison helpers.
