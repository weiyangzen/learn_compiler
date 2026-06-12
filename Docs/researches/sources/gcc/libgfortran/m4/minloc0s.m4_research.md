# Research: sources/gcc/libgfortran/m4/minloc0s.m4

## Purpose
- Generates whole-array character `MINLOC` routines that return the index vector of the lexicographically smallest string.

## Important APIs/Data Structures
- Uses `iforeach-s.m4` string-aware traversal and `compare_fcn` for string ordering.
- Tracks the current best string via `const atype_name *minval`.
- Expands masked and scalar-mask variants alongside the base implementation.

## Control Flow
- Starts with `minval = NULL`, accepts the first encountered element, and then updates on lexicographically smaller strings.
- Tie handling is controlled by `back`, switching between non-strict and strict string comparison.
- Destination indices are rewritten from the traversal counts whenever a new best string appears.

## Dependencies
- Depends on the string foreach template, `iparm.m4`, and generated C headers including `string.h` and `assert.h`.
- Uses character comparison support supplied by the included template family.

## Integration Points
- Generates `generated/minloc0_*_s*.c` files for character kinds.
- Complements numeric `minloc0` while reusing the same whole-array location pattern.

## Risks
- String ordering semantics remain raw-comparison based, which is correct for Fortran storage comparison but not locale-sensitive.
- Shared pointer-to-best-element logic means incorrect result copying in the template would surface here.

## Test/Build Signals
- Character duplicate minima and masked empty-array behavior are useful regression points.
- Build success confirms the string-aware foreach template and comparison helpers are wired correctly.
