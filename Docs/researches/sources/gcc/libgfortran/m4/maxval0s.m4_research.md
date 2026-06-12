# Research: sources/gcc/libgfortran/m4/maxval0s.m4

## Purpose
- Generates character `MAXVAL` over an entire array, returning the lexicographically greatest element itself rather than its index.

## Important APIs/Data Structures
- Includes `iforeach-s2.m4`, which is the character whole-array traversal template for character results.
- Tracks a `const atype_name *retval` pointer to the current best string.
- Expands unmasked, masked, and scalar-mask variants under `HAVE_<atype>` and `HAVE_<rtype>` guards.

## Control Flow
- The unmasked traversal starts with `retval = ret` and replaces it whenever `compare_fcn(base, retval, len) > 0`.
- The masked traversal only considers elements with true mask values.
- The shared scalar-mask wrapper from `iforeach-s2.m4` handles the trivial scalar-mask case.

## Dependencies
- Depends on `libgfortran.h`, `stdlib.h`, `string.h`, `assert.h`, `limits.h`, `iparm.m4`, and the character-aware whole-array template.
- Uses string comparison helpers selected by the included traversal template.

## Integration Points
- Produces the generated character `MAXVAL` implementations for kind-1 and kind-4 strings.
- Complements `maxval1s.m4`, which handles the `DIM`-reducing case instead of the full-array case.

## Risks
- Pointer-based best-value tracking means the template must correctly copy the final selected string into the return storage; that contract lives in `iforeach-s2.m4`.
- Character comparison remains storage-order-based, not locale-aware.

## Test/Build Signals
- Whole-array character reductions with masks and ties are the clearest correctness probes.
- Build success depends on the presence of `iforeach-s2.m4` and the character result-copy support it provides.
