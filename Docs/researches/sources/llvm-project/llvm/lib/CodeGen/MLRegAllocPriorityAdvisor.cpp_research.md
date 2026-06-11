# Research: sources/llvm-project/llvm/lib/CodeGen/MLRegAllocPriorityAdvisor.cpp

Source group: `group-006288-fe4c3932567e`
Grouped report: `Docs/researches/groups/group-006288-fe4c3932567e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MLRegAllocPriorityAdvisor.cpp`
- Purpose: implements ML-guided priority scoring for greedy register allocation, analogous to the eviction advisor but much simpler. `MLPriorityAdvisor` extracts three scalar features from a `LiveInterval` and asks a model for a float priority.
- Important symbols/config: `RA_PRIORITY_FEATURES_LIST` defines `li_size`, `stage`, and `weight`; output tensor is `priority`. Release mode uses `ReleaseModeModelRunner<NoopSavedModelImpl>` or `InteractiveModelRunner`; development mode optionally uses training/logging infrastructure behind `LLVM_HAVE_TFLITE`.
- Dependencies/integration: depends on `RegAllocPriorityAdvisor`, `RAGreedy`, `SlotIndexes`, and RA support analyses. Legacy analysis providers install the right advisor mode and request `SlotIndexesWrapperPass`.
- Risks/study notes: model input is intentionally tiny, so the learned policy can only refine ordering from coarse live-range metadata, not deeper CFG/interference structure. In development mode, if no training model is active, decisions fall back to the default advisor but are still logged, which is useful for imitation/offline learning. There is a minor visible code smell in `doInitialization` ending with `return false; ;`, harmless but worth noting.
