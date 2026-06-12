# Research: sources/gcc/libgfortran/m4/maxval.m4

## Purpose
- Generates numeric `MAXVAL` reductions over whole arrays and along a dimension.

## Important APIs/Data Structures
- Includes `iparm.m4` and `ifunction.m4` and expands `ARRAY_FUNCTION`, `MASKED_ARRAY_FUNCTION`, and `SCALAR_ARRAY_FUNCTION`.
- Uses `atype_min`, `atype_inf`, and `atype_nan` to seed empty and NaN-sensitive comparisons correctly by type family.
- Carries a scalar accumulator `result` and, in masked paths, a `non_empty_p` flag.

## Control Flow
- Unmasked reductions initialize `result` to the appropriate minimum sentinel and update on greater values.
- Floating cases preserve NaN semantics by detecting and propagating NaN when needed.
- Masked reductions only incorporate selected elements and retain sentinel output when no element is selected.

## Dependencies
- Depends on the generic section-reduction framework in `ifunction.m4` and type constants from `iparm.m4`.
- Uses libgfortran descriptor/runtime helpers visible through the generated template.

## Integration Points
- Expands into per-kind `generated/maxval_*.c` implementations.
- Shares its framework with `minval`, `sum`, and `product`, differing mainly in initialization and comparison logic.

## Risks
- Sentinel and NaN handling are compact but subtle; changes can affect only floating or unsigned cases in nonobvious ways.
- Masked empty-section semantics depend on the `non_empty_p` flag being updated correctly across all paths.

## Test/Build Signals
- Floating-point NaN cases and all-false masked sections are the most diagnostic correctness tests.
- Build gating through `HAVE_<atype>` and `HAVE_<rtype>` shows only supported target kinds are emitted.
