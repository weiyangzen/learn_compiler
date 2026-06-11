# Research: sources/llvm-project/llvm/lib/Analysis/InlineAdvisor.cpp

Source group: `group-006254-d320d4cfa0f0`
Grouped report: `Docs/researches/groups/group-006254-d320d4cfa0f0_research.md`

## `sources/llvm-project/llvm/lib/Analysis/InlineAdvisor.cpp`
- Purpose: implements inline-advisor orchestration, including default advisor behavior, mandatory advice, replay wrapping, optional plugin substitution, optional IR2Vec setup, and remark/statistics plumbing.
- Important types/functions: `InlineAdvice`, `DefaultInlineAdvice`, `MandatoryInlineAdvice`, `InlineAdvisor`, `InlineAdvisorAnalysis::Result::tryCreate`, `getDefaultInlineAdvice`, `shouldInline`, `setInlineRemark`, `emitInlinedInto`, and `AnnotateInlinePassName`.
- Decision flow: `getDefaultInlineAdvice` gathers analyses from `FunctionAnalysisManager`, computes `InlineCost` through `getInlineCost`, then calls `shouldInline`. `shouldInline` handles always/never/too-costly cases, optional deferral via `shouldBeDeferred`, emits ORE remarks, and optionally adds an `inline-remark` function attribute to the callsite.
- Advisor lifecycle: `InlineAdvisor` constructor enables `ImportedFunctionsInliningStatistics` when configured; destructor dumps stats. `getAdvice` routes either to mandatory-only decisions (`getMandatoryKind`) or advisor-specific advice generation.
- Dependencies/integration: central glue among `InlineCost`, `OptimizationRemarkEmitter`, `ProfileSummaryAnalysis`, `TargetIRAnalysis`, `AssumptionAnalysis`, `EphemeralValuesAnalysis`, replay advisors, and imported-function stats. It is the top-level policy layer above raw inline-cost analysis.
- Risks/study notes: several behaviors are compile-time gated (`LLVM_HAVE_TFLITE`, TF AOT, plugin registration). `shouldBeDeferred` uses caller-of-caller cost reasoning and can change profitability in nonlocal ways; if studying inline decisions end-to-end, read `shouldInline` and `shouldBeDeferred` alongside `InlineCost.cpp`.
