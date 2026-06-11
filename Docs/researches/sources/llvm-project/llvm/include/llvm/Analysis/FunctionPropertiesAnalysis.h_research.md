# Research: sources/llvm-project/llvm/include/llvm/Analysis/FunctionPropertiesAnalysis.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/FunctionPropertiesAnalysis.h`
- Purpose: function-level structural/statistical feature extraction, including optional IR2Vec embedding capture.
- Important symbols: `FunctionPropertiesInfo` with many counters, static constructors `getFunctionPropertiesInfo(...)`, printer/statistics passes, and `FunctionPropertiesUpdater` for post-inlining maintenance.
- Dependencies: `IR2Vec`, `DominatorTree`, `LoopInfo`, `FunctionAnalysisManager`, `DenseSet`.
- Integration role: produces a rich feature vector for tooling, heuristics, or ML workflows; updater is tailored to `InlineFunction`-style localized CFG edits.
- Risks/study notes: many counters are aggregate heuristics, not semantic facts. Equality/operator support suggests regression testing use. Because embeddings depend on optional vocabulary, callers must distinguish scalar counters from ML-derived state.
