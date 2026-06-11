# Research: sources/llvm-project/clang/lib/Analysis/FlowSensitive/SmartPointerAccessorCaching.cpp

Source group: `group-004846-d120b45cec9a`
Grouped report: `Docs/researches/groups/group-004846-d120b45cec9a_research.md`

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/SmartPointerAccessorCaching.cpp`
- Purpose: detects smart-pointer-like APIs whose `operator*`, `operator->`, `get`, or `value` should be treated as returning the same underlying pointee for caching/model reuse.
- Important symbols: return-type helpers (`getLikeReturnType`, `valueLikeReturnType`, `pointerLikeReturnType`, `findReturnType`), AST matcher definitions (`smartPointerClassWithGetLike`, `smartPointerClassWithValueLike`, `smartPointerClassWithGetOrValue`, `pointerClass`), exported matcher builders, `getCanonicalSmartPointerLikeOperatorCallee`.
- Dependencies: AST/matcher APIs, canonical type comparisons, operator metadata.
- Integration role: shared matcher/canonicalization layer used by higher-level models (notably optional and statusor) to cache dereference/get-style results instead of inventing fresh objects on each const accessor.
- Risks/study notes: recognition is structural, based on const zero-arg methods and compatible return types; it does not inspect semantics. Profiles reportedly did not justify caching the method search itself, so type scanning remains linear over methods.
