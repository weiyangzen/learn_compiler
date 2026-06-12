# Research: sources/llvm-project/flang-rt/lib/runtime/extrema-minloc.cpp

## Purpose
Defines ABI entry points for total-rank `MINLOC` across supported intrinsic element categories and kinds.

## Important APIs/Data Structures
Exports `MinlocCharacter`, signed integer kind wrappers, unsigned kind wrappers, and real kind wrappers. Each wrapper receives result/source descriptors, result integer kind, source location, optional mask, and `BACK`.

## Control Flow
Character arrays dispatch through `CharacterMaxOrMinLoc<false>`. Numeric arrays call `TotalNumericMaxOrMinLoc<CAT, KIND, false>`, which allocates a one-dimensional result of length source rank and runs a total reduction.

## Dependencies
Depends on `extrema.h` for comparison, descriptor validation/allocation, mask handling, and kind-specific result writing.

## Integration Points
Used by frontend lowering of `MINLOC(array)` without `DIM=`. It is a thin ABI layer over the shared extrema reduction templates.

## Risks
All supported kinds must remain represented. Floating-point NaN handling, character ordering, and tie-breaking through `BACK` are compliance-sensitive. Wrapper/template mismatches would be hard to catch at compile time.

## Test/Build Signals
Tests should include all type families, multiple ranks, all-masked results, NaN values, character ordering, and `BACK` tie behavior.
