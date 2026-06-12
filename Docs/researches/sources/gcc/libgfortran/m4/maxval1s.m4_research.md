# Research: sources/gcc/libgfortran/m4/maxval1s.m4

## Purpose
- Generates character `MAXVAL` with a `DIM` argument, returning the lexicographically greatest string from each reduced section.

## Important APIs/Data Structures
- Includes `ifunction-s2.m4`, the character-to-character section-reduction template.
- Uses `const atype_name *retval` to track the winning string per section.
- Initializes masked destinations by filling them with zero bytes when no element is selected.

## Control Flow
- Each section starts from the first element and updates `retval` when `compare_fcn(src, retval, string_len) > 0`.
- In the masked path, it first scans for the first true mask element, then continues comparisons only on selected entries.
- Scalar-mask wrappers are emitted via the shared template.

## Dependencies
- Depends on `ifunction-s2.m4`, `iparm.m4`, and string comparison helpers from the character templates.
- Uses libgfortran descriptor helpers through the shared template layer.

## Integration Points
- Produces the per-kind generated character `MAXVAL` section reducers under `generated/maxval1_*.c`.
- Mirrors `minval1s.m4` with only the comparison direction changed.

## Risks
- The masked path’s two-phase scan is subtle and can fail specifically for sections whose first selected element is not the best one.
- Destination initialization to zero bytes defines the no-selected-element behavior, so changing that sentinel would alter runtime results.

## Test/Build Signals
- Dimension-reduction tests with sparse masks are the strongest signal for this file.
- Build depends on successful expansion of character result-copying section templates.
