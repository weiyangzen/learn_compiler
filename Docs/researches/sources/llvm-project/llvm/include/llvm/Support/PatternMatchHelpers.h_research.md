# Research: sources/llvm-project/llvm/include/llvm/Support/PatternMatchHelpers.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/PatternMatchHelpers.h`
- Purpose: small reusable matcher combinator library shared by multiple LLVM pattern-match subsystems.
- Key symbols: `match_combine_or`, `match_combine_and`, factories `m_CombineOr`, `m_CombineAnd`, `m_Isa`, `match_deferred`, `match_bind`.
- Dependencies/integration/risk: depends on LLVM casting utilities; everything is header-only templates. Study note: helpers assume a matcher protocol of `.match(V)` and are deliberately generic enough to span IR, SCEV, and VPlan matching layers.
