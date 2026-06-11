# Research: sources/llvm-project/llvm/lib/Analysis/ScalarEvolutionNormalization.cpp

Source group: `group-006260-6bfb08bc07c6`
Grouped report: `Docs/researches/groups/group-006260-6bfb08bc07c6_research.md`

## `sources/llvm-project/llvm/lib/Analysis/ScalarEvolutionNormalization.cpp`
- Purpose: rewrites add recurrences into normalized or denormalized forms for post-increment use handling.
- Important symbols: `TransformKind`, `NormalizeDenormalizeRewriter`, `visitAddRecExpr`, `normalizeForPostIncUse`, `normalizeForPostIncUseIf`, `denormalizeForPostIncUse`.
- Dependencies/configuration: depends on `ScalarEvolution`, `SCEVRewriteVisitor`, `SCEVAddRecExpr`, and loop predicates supplied as `NormalizePredTy` / `PostIncLoopSet`.
- Integration role: provides a reusable expression transform around loop post-inc users, likely consumed by loop analyses/transforms that want a canonical “pre-inc” or “post-inc” view.
- Risks: invertibility is optional; if `CheckInvertible` is requested and denormalization does not reconstruct the original SCEV, normalization returns `nullptr`. Wrap flags are rebuilt as `FlagAnyWrap`, so exact nowrap provenance is not preserved here.
- Study notes: normalization is implemented as recursive subtraction of the normalized step recurrence; denormalization is the symmetric repeated addition.
