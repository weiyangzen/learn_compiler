# Research: sources/gcc/libgfortran/m4/minval.m4

## Purpose
- Generates numeric `MINVAL` implementations over full arrays and along a dimension.

## Important APIs/Data Structures
- Expands the generic section-reduction macros from `ifunction.m4`.
- Uses `atype_max`, `atype_inf`, and `atype_nan` from `iparm.m4` to seed and propagate results correctly.
- Carries a scalar accumulator `result` and mask bookkeeping for empty masked sections.

## Control Flow
- Initializes `result` to the appropriate maximal sentinel and updates it whenever a smaller element is seen.
- Floating-point code includes NaN propagation logic analogous to `maxval.m4`.
- Masked reductions skip unselected elements and return the sentinel when no element is selected.

## Dependencies
- Depends on `ifunction.m4`, `iparm.m4`, and libgfortran descriptor/runtime helpers.
- Emission is guarded by type-availability macros.

## Integration Points
- Generates `generated/minval_*.c` sources.
- Serves as the comparison-inverted counterpart of `maxval.m4`.

## Risks
- Sentinel selection differs for signed, unsigned, and floating families, so changes here can break only specific type classes.
- NaN and empty-mask handling are subtle and rely on compact state variables rather than separate code paths.

## Test/Build Signals
- Floating NaN cases and masked empty slices are the highest-signal correctness tests.
- Build success indicates the generic reduction framework and per-kind feature guards remain aligned.
