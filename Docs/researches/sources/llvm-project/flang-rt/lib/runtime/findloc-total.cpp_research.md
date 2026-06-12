# Research: sources/llvm-project/flang-rt/lib/runtime/findloc-total.cpp

## Purpose
Defines the ABI entry point for total-rank `FINDLOC`, returning the location vector of the first or last matching array element.

## Important APIs/Data Structures
Exports `RTDEF(Findloc)(Descriptor &result, const Descriptor &x, const Descriptor &target, int kind, int dim, const char *source, int line, const Descriptor *mask, bool back)`.

## Control Flow
The function establishes a one-dimensional integer result whose length is the source rank, validates the requested result integer kind, classifies source and target descriptors, and dispatches through `findloc.h` total helper templates. Accumulators traverse the descriptor and write zeros if no match is found.

## Dependencies
Includes `findloc.h` for descriptor reduction traversal, equality predicates, and kind dispatch.

## Integration Points
Called by generated code for `FINDLOC(array, value)` without `DIM=`. It integrates with the same reduction framework as extrema intrinsics.

## Risks
Result allocation and one-based indexing must match Fortran rules. Mixed numeric kind comparison, complex equality, character length comparison, logical truth extraction, and `BACK` early/late traversal are sensitive.

## Test/Build Signals
Tests should cover every supported category, cross-kind numeric targets, complex targets with zero/nonzero imaginary parts, character lengths, logicals, masks, no-match results, and `BACK`.
