# Research: sources/gcc/libgfortran/m4/sum.m4

## Purpose
- Generates implementations of the `SUM` intrinsic.

## Important APIs/Data Structures
- Uses `ifunction.m4` to expand unmasked, masked, and scalar-mask reducers.
- Maintains a scalar accumulator `result` initialized to zero.
- Emits typed routines under `HAVE_<atype>` and `HAVE_<rtype>` guards.

## Control Flow
- Unmasked reductions add every source element into `result`.
- Masked reductions only add elements selected by the logical mask.
- Descriptor allocation, section traversal, and scalar-mask handling come from the shared template.

## Dependencies
- Depends on `iparm.m4`, `ifunction.m4`, and libgfortran descriptor/runtime helpers.
- Uses the same framework as `PRODUCT`, `MAXVAL`, and other dimension-reducing intrinsics.

## Integration Points
- Generates `generated/sum_*.c` runtime implementations.
- Serves as one of the simplest consumers of the generic section-reduction template.

## Risks
- Overflow semantics are purely type-driven and unchecked.
- Most behavior depends on the shared template, so local simplicity can hide template-level regressions.

## Test/Build Signals
- Sectioned, masked, and empty reductions are the key tests, even though the reduction body itself is trivial.
- Build success depends on the generic reduction generator and the enabled type set.
