# Research: sources/llvm-project/llvm/include/llvm/Analysis/ScalarEvolutionPatternMatch.h

Source group: `group-006162-c716e6ce1ac7`
Grouped report: `Docs/researches/groups/group-006162-c716e6ce1ac7_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/ScalarEvolutionPatternMatch.h`
Purpose: header-only matcher DSL for `SCEV` trees, modeled after LLVM IR pattern matchers, to make canonical SCEV shape checks cheap and readable. Important symbols: `SCEVPatternMatch::match`, binders like `m_SCEV`, constant predicates (`m_scev_Zero`, `m_scev_SpecificInt`, `m_scev_APInt`), structural matchers (`m_scev_Add`, `m_scev_Mul`, `m_scev_SExt`, `m_scev_AffineAddRec`), and the nontrivial `m_scev_URem` matcher that reconstructs `%` patterns using `ScalarEvolution`. Dependencies are heavy on `ScalarEvolution.h`, `ScalarEvolutionExpressions.h`, LLVM casting, `APInt`, and loop objects; it is meant for optimization/codegen analyses that inspect normalized SCEVs. Risks/study notes: vector SCEVs are asserted away in constant matchers, wrap-flag matching is exact, and some matchers intentionally encode canonical forms rather than arbitrary algebraic equivalence.
