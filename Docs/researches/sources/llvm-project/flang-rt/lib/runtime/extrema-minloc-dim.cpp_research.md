# Research: sources/llvm-project/flang-rt/lib/runtime/extrema-minloc-dim.cpp

## Purpose
Defines the ABI entry point for `MINLOC` with a `DIM=` argument.

## Important APIs/Data Structures
Exports `RTDEF(MinlocDim)(Descriptor &result, const Descriptor &x, int kind, int dim, const char *source, int line, const Descriptor *mask, bool back)`.

## Control Flow
Delegates directly to `TypedPartialMaxOrMinLoc<false>`, preserving descriptors, result kind, dimension, mask, source location, and `BACK`.

## Dependencies
Includes `extrema.h`, which implements the partial location reduction and type-specific comparison.

## Integration Points
Called by generated code for `MINLOC(array, DIM=...)`. It parallels `extrema-maxloc-dim.cpp` and shares the same descriptor/mask/reduction machinery.

## Risks
Because this is an ABI wrapper, the key risks are signature mismatch and incorrect template selection. The false template argument is what selects minimum rather than maximum comparison.

## Test/Build Signals
Tests should cover dimensional `MINLOC` over numeric and character arrays, masked reductions, scalar masks, ties, `BACK`, and result integer kind conversion.
