# Research: sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegalizeMutations.cpp

Source group: `group-006280-3e3c43247911`
Grouped report: `Docs/researches/groups/group-006280-3e3c43247911_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/GlobalISel/LegalizeMutations.cpp`
- Purpose: library of mutation factories that transform `LegalityQuery` types into replacement `(type index, LLT)` pairs for legalization actions.
- Important symbols/config:
  - Factories include `changeTo`, `changeElementTo`, `changeElementCountTo`, `changeElementSizeTo`, `widenScalarOrEltToNextPow2`, `widenScalarOrEltToNextMultipleOf`, `moreElementsToNextPow2`, and `scalarize`.
- Dependencies/integration:
  - Used by `LegalizerInfo` rule builders to describe how illegal types should be rewritten.
- Behavior highlights:
  - Mutations mostly preserve surrounding structure while changing scalar size, element type, or element count based on constants or another type slot in the query.
- Risks:
  - Assumes queried types support the requested transformation; e.g. callers must avoid nonsensical vector/scalar conversions.
  - `moreElementsToNextPow2` and power-of-two widening bake in specific legalization heuristics.
- Study notes:
  - Best read alongside predicate/rule-builder code; on its own this file is a compact set of type-rewrite combinators.
