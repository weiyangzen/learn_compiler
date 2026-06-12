# Research: sources/gcc/libgfortran/m4/minloc2s.m4

## Purpose
- Generates rank-one character `MINLOC` helpers that return a scalar position rather than an index vector.

## Important APIs/Data Structures
- Emits explicit scalar and masked entry points using descriptor access directly.
- Uses `compare_fcn`, `gfc_array_l1` mask descriptors, and a scalar `GFC_LOGICAL_4 *mask` wrapper.
- Tracks the current best string pointer while returning a 1-based scalar index.

## Control Flow
- The base function scans the one-dimensional string array and updates the return index when a smaller string appears.
- The masked descriptor variant normalizes mask storage, finds the first selected candidate, then continues scanning masked elements only.
- A scalar-mask wrapper forwards to the unmasked function when the scalar mask is absent or true.

## Dependencies
- Depends on `iparm.m4`, `libgfortran.h`, `assert.h`, and descriptor helpers for mask normalization.
- Uses the same string comparison pattern as the other character location templates.

## Integration Points
- Produces `generated/minloc2_*_s*.c` outputs for scalar character `MINLOC`.
- Complements the vector-return and section-return character `MINLOC` generators with a hand-coded scalar interface.

## Risks
- The masked implementation uses a local variable named `maxval` for the best string in the inspected source, which is semantically a minimum tracker and could confuse future maintenance.
- Because this file is hand-written rather than template-shared, fixes in sibling files may not automatically apply here.

## Test/Build Signals
- Rank-one character minima with masks and tied values are the most relevant regression tests.
- Build success verifies that the explicit scalar API remains consistent with surrounding generated runtime code.
