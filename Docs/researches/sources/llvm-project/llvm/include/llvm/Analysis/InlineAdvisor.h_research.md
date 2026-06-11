# Research: sources/llvm-project/llvm/include/llvm/Analysis/InlineAdvisor.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/InlineAdvisor.h`
- Purpose: abstraction layer for inlining decision engines, spanning default heuristics, ML-backed modes, replay modes, and plugin-provided advisors.
- Important symbols: `InliningAdvisorMode`, `InlinePass`, `InlineContext`, `InlineAdvice`, `DefaultInlineAdvice`, `InlineAdvisor`, `DefaultInlineAdvisor`, `PluginInlineAdvisorAnalysis`, `InlineAdvisorAnalysis`, and helper APIs like `shouldInline`, `emitInlinedInto`, `setInlineRemark`.
- Dependencies: CGSCC/new PM infrastructure, `InlineCost`, `LazyCallGraph`, ORE, imported-function stats, optional IR2Vec initialization path.
- Integration role: decouples callsite evaluation from the inliner driver, and preserves a record/reward lifecycle through `InlineAdvice` so training/logging advisors can observe actual outcomes.
- Risks/study notes: the contract is strict: exactly one `record*` path must be called for each advice object, enforced by destructor assertions. The module analysis owns advisor creation and invalidation policy; plugin and ML modes extend the same interface without changing inliner callsites.
