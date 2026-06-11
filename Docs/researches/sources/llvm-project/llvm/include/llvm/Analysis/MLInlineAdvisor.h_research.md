# Research: sources/llvm-project/llvm/include/llvm/Analysis/MLInlineAdvisor.h

Source group: `group-006160-c356e51f86f6`
Grouped report: `Docs/researches/groups/group-006160-c356e51f86f6_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/MLInlineAdvisor.h`
- Purpose: declares an `InlineAdvisor` specialization that drives inlining with an ML model plus fallback/default advice, and an `MLInlineAdvice` type that records post-inline outcomes.
- Important symbols: `MLInlineAdvisor`, `MLInlineAdvice`, `getAdviceImpl`, `getMandatoryAdvice`, `getAdviceFromModel`, `onPassEntry/onPassExit`, `onSuccessfulInlining`, `getCachedFPI`, `getInitialFeatureMap`, `ForceStop`, `FPICache`, `FunctionLevels`, `DeadFunctions`.
- Dependencies: builds on `InlineAdvisor`, `LazyCallGraph`, `FunctionPropertiesAnalysis`, `MLModelRunner`, `OptimizationRemarkEmitter`, and `ProfileSummaryInfo`; caches `FunctionPropertiesInfo` in `std::map` specifically for stable references.
- Integration role: sits in the inliner pipeline, tracks SCC/call graph state, exposes feature tensors to a model runner, and couples advice objects with actual inline success/failure bookkeeping.
- Risks/study notes: this header exposes substantial mutable cross-pass state (`CurrentIRSize`, node/edge counters, dead-function tracking, caches), so correctness depends on tight lifecycle discipline; `MLInlineAdvice` snapshots caller FPI pre-inline and can restore/update cache on failure, which is a key consistency hook to study in the implementation.
