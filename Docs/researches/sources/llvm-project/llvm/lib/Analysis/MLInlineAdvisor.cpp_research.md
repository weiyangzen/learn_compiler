# Research: sources/llvm-project/llvm/lib/Analysis/MLInlineAdvisor.cpp

Source group: `group-006257-c04a7c5498c2`
Grouped report: `Docs/researches/groups/group-006257-c04a7c5498c2_research.md`

## `sources/llvm-project/llvm/lib/Analysis/MLInlineAdvisor.cpp`
- Purpose: Implements the ML-backed `InlineAdvisor` bridge for LLVM’s inliner, supporting either an embedded AOT model (`ReleaseModeModelRunner`) or an interactive runtime channel (`InteractiveModelRunner`).
- Important symbols/configuration: `getReleaseModeAdvisor`, `MLInlineAdvisor`, `MLInlineAdvice`, `DecisionName`/`DefaultDecisionName`/`RewardName`, `SizeIncreaseThreshold`, `SkipPolicy`, `ModelSelector`, `InteractiveChannelBaseName`, `InteractiveIncludeDefault`, `StopImmediatelyForTest`.
- Dependencies: Relies on `ModuleAnalysisManager`, `LazyCallGraph`, `ProfileSummaryAnalysis`, `FunctionPropertiesAnalysis`, `TargetIRAnalysis`, `OptimizationRemarkEmitter`, `DominatorTreeAnalysis`, inline-cost feature helpers, and optionally `IR2VecVocabAnalysis`.
- Integration role: Builds the tensor feature map, tracks module-wide state (`NodeCount`, `EdgeCount`, IR size, callsite “height”), populates tensors in `getAdviceImpl`, and updates internal state after inlining via `onSuccessfulInlining`. `MLInlineAdvice` emits optimization remarks and preserves/update analysis state around attempted/successful inlines.
- Risks: Feature ordering is ABI-like and tightly coupled to model expectations via macro-generated indices. State maintenance around SCC splits/merges, callee deletion, and cached `FunctionPropertiesInfo` is subtle. `ForceStop` hard-disables further ML tracking once IR growth exceeds `SizeIncreaseThreshold`. `reportContextForRemark()` reads every tensor as `int64_t`, which looks unsafe if optional IR2Vec float embeddings are present.
- Study notes: Read constructor logic first: it precomputes `FunctionLevels` from SCCs and extends the feature map for IR2Vec/default-decision cases. Then trace `getAdviceImpl` for the actual decision path and `onPassEntry`/`onPassExit` for how cgscc pipeline mutations are reflected in module features.
