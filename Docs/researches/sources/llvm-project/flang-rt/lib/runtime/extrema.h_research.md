# Research: sources/llvm-project/flang-rt/lib/runtime/extrema.h

## Purpose
Provides the shared template implementation for `MAXLOC`, `MINLOC`, `MAXVAL`, `MINVAL`, and `NORM2` over supported source categories, ranks, masks, dimensions, and result kinds.

## Important APIs/Data Structures
Core types include `NumericCompare`, `CharacterCompare`, `ExtremumLocAccumulator`, `NumericExtremumAccumulator`, and `CharacterExtremumAccumulator`. Helper templates such as `LocationHelper`, `DoMaxOrMinLoc`, `TypedPartialMaxOrMinLoc`, `TotalNumericMaxOrMinLoc`, `MaxOrMinHelper`, and `CharacterMaxOrMinHelper` drive type/kind dispatch.

## Control Flow
Location reductions maintain the best value and source subscripts while traversing descriptors with `DoTotalReduction` or partial reduction helpers. Value reductions accumulate extrema values and write result descriptors. Dispatch first checks descriptor type/category and result integer kind, then applies integer/floating/character kind functors.

## Dependencies
Depends on `reduction-templates.h`, character comparison, reduction public headers, float128 support, standard math/limits/type traits, and descriptor type metadata.

## Integration Points
Included by the small ABI wrapper files for maxloc/minloc/maxval/minval/norm2. It is the main policy layer between public intrinsic symbols and generic descriptor reduction traversal.

## Risks
Template behavior encodes Fortran semantics for tie-breaking, one-based locations, NaN replacement, character comparison, masks, and result allocation. A generic change can affect many intrinsics and kinds.

## Test/Build Signals
Comprehensive tests should cover total and dimensional reductions, masks including scalar false, all supported categories/kinds, ties with `BACK`, empty arrays, NaNs, and allocation failures. Build signals are template instantiation errors in wrapper translation units.
