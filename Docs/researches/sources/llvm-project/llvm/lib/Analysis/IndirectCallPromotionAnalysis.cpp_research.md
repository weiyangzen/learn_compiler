# Research: sources/llvm-project/llvm/lib/Analysis/IndirectCallPromotionAnalysis.cpp

Source group: `group-006254-d320d4cfa0f0`
Grouped report: `Docs/researches/groups/group-006254-d320d4cfa0f0_research.md`

## `sources/llvm-project/llvm/lib/Analysis/IndirectCallPromotionAnalysis.cpp`
- Purpose: selects profitable promotion candidates from indirect-call value profile metadata.
- Configuration knobs: `-icp-remaining-percent-threshold`, `-icp-total-percent-threshold`, `-icp-minimum-count-threshold`, `-icp-max-prom`, and `-icp-max-num-vtables`.
- Core heuristic: `isPromotionProfitable` requires candidate count to clear absolute, remaining-count, and total-count thresholds. `getProfitablePromotionCandidates` scans sorted value-profile targets in order and stops at the first unprofitable target.
- Main API: `getPromotionCandidatesForInstruction` fetches `InstrProfValueData` via `getValueProfDataFromInst`, enlarges the requested array size to at least `MaxNumPromotions`, computes `NumCandidates`, and returns the backing `MutableArrayRef`.
- Dependencies/integration: relies on instruction profile metadata (`InstrProf.h`) and is intended as analysis support for ICP transforms, not a transform itself.
- Risks/study notes: profitability depends on target ordering already being by descending count. Early stop means a later candidate is never considered once one fails, so correctness assumes monotonic desirability of sorted counts.
