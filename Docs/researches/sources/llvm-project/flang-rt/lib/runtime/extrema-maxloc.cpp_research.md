# Research: sources/llvm-project/flang-rt/lib/runtime/extrema-maxloc.cpp

## Purpose
Defines ABI entry points for total-rank `MAXLOC` across supported intrinsic element categories and kinds.

## Important APIs/Data Structures
Exports `MaxlocCharacter`, `MaxlocInteger1/2/4/8/16`, `MaxlocUnsigned1/2/4/8/16`, and `MaxlocReal4/8/10/16` when those kinds are available. All take a result descriptor, source descriptor, result integer kind, source location, optional mask, and `BACK`.

## Control Flow
Character values dispatch through `CharacterMaxOrMinLoc<true>`. Numeric wrappers call `TotalNumericMaxOrMinLoc<CAT, KIND, true>`, which allocates the result vector and performs a total reduction through `ExtremumLocAccumulator`.

## Dependencies
All substantive logic comes from `extrema.h`: comparison, descriptor allocation, mask handling, kind validation, and result writing.

## Integration Points
Used by lowering of `MAXLOC(array)` without `DIM=`. It shares template implementation with `MINLOC`, `MAXVAL`, and partial location reductions.

## Risks
Wrapper coverage must stay aligned with supported runtime type kinds. Floating-point comparisons intentionally handle NaNs and ties; regressions in dispatch or boolean template selection affect numerical conformance.

## Test/Build Signals
Tests should cover each available type family, masks, empty/all-masked arrays, NaN placement, ties with both `BACK` settings, and result integer kinds.
