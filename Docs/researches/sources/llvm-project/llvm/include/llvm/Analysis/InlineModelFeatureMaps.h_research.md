# Research: sources/llvm-project/llvm/include/llvm/Analysis/InlineModelFeatureMaps.h

Source group: `group-006159-3db8503101fc`
Grouped report: `Docs/researches/groups/group-006159-3db8503101fc_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/InlineModelFeatureMaps.h`
- Purpose: defines the feature layout shared by heuristic and ML-based inline models.
- Important symbols: macro inventories `INLINE_COST_FEATURE_ITERATOR` and `INLINE_FEATURE_ITERATOR`; enums `InlineCostFeatureIndex` and `FeatureIndex`; `InlineCostFeatures` fixed array; `InlineFeatures` dynamic vector; exported tensor/decision names (`DecisionName`, `InlineDecisionSpec`, etc.).
- Dependencies: `TensorSpec` for model binding, `Compiler.h` for ABI/export, and standard containers.
- Integration role: provides stable feature ordering/naming for model runners, logging, and translation from heuristic cost components to ML feature indices via `inlineCostFeatureToMlFeature`.
- Risks: feature order is ABI-like for models; changing macros or enum ordering breaks model compatibility. `FeatureIndex` is intentionally not a fixed-size “all features” enum because embeddings are runtime-sized.
- Study notes: `isHeuristicInlineCostFeature()` marks which cost entries directly contribute to the classic heuristic; non-cost features and embeddings extend that base.
