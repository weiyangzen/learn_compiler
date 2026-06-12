# Research: sources/gcc/libgfortran/m4/minval0s.m4

## Purpose
- Generates whole-array character `MINVAL`, returning the lexicographically smallest string element.

## Important APIs/Data Structures
- Includes `iforeach-s2.m4` and uses `compare_fcn` to compare character elements.
- Tracks the current best element through `const atype_name *retval`.
- Expands masked and scalar-mask variants in addition to the base traversal.

## Control Flow
- Initializes `retval` to the destination storage and replaces it when a source string compares smaller.
- Masked traversal only considers true mask elements.
- The shared foreach-character template handles final copying into the returned character storage.

## Dependencies
- Depends on `iparm.m4`, `iforeach-s2.m4`, libgfortran descriptor helpers, and standard headers emitted in the generated prologue.
- Uses template-provided string comparison helpers.

## Integration Points
- Produces generated character `MINVAL` full-array implementations.
- Complements `minval1s.m4`, which handles sectioned reduction instead of whole-array reduction.

## Risks
- Like `maxval0s`, correctness depends on the character foreach template copying the winning string rather than only retaining its pointer.
- Any change in string comparison helper semantics affects all character min/max value generators.

## Test/Build Signals
- Whole-array masked character minima and tied strings are strong targeted tests.
- Build success depends on the character whole-array template stack being present and consistent.
