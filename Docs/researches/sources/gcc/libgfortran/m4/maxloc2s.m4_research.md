# Research: sources/gcc/libgfortran/m4/maxloc2s.m4

## Purpose
- Generates scalar-result character `MAXLOC` helpers for rank-one reductions, including mask descriptor and scalar-mask front ends.

## Important APIs/Data Structures
- Emits explicit C functions rather than using `ifunction*` or `iforeach*` wrappers.
- Uses `compare_fcn`, `gfc_array_l1` mask descriptors, scalar `GFC_LOGICAL_4 *mask` wrappers, and the optional `back` argument.
- Tracks the best string via `const atype_name *maxval` and returns a scalar index of the selected element.

## Control Flow
- The base function scans the one-dimensional character array and updates the returned 1-based index when a better string is found.
- The masked descriptor variant normalizes logical storage, finds the first selected element, then continues comparisons only on true mask entries.
- The scalar-mask wrapper bypasses the mask descriptor path when the scalar mask is absent or true.

## Dependencies
- Depends on `libgfortran.h`, `assert.h`, `string.h`, and type/name metadata from `iparm.m4`.
- Uses descriptor helpers for mask normalization and extent/stride access.

## Integration Points
- Generates `generated/maxloc2_*_s*.c` style helpers used for scalar-return character location intrinsics.
- Connects the shared string comparison idiom from the other character location templates to a hand-written scalar API shape.

## Risks
- The file duplicates mask normalization logic instead of using a shared template, so fixes in other location generators may not propagate here.
- A masked path bug can specifically affect rank-one character arrays while leaving higher-rank variants correct.

## Test/Build Signals
- Rank-one masked character arrays are the natural focused tests, especially when the first true mask element is not the final winner.
- Build success verifies that the explicit scalar and descriptor-entry signatures remain aligned with the rest of the generated runtime.
