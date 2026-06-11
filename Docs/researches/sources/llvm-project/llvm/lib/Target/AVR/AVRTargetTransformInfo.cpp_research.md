# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRTargetTransformInfo.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRTargetTransformInfo.cpp`
Purpose: customizes loop strength reduction cost comparison for AVR.
Important symbols/configuration: `AVRTTIImpl::isLSRCostLess()` prioritizes instruction count first, then effective register pressure (`NumRegs + extra temp if NumBaseAdds != 0`), then other cost tuple fields.
Dependencies: `TargetTransformInfo::LSRCost`.
Integration role: influences mid-end optimization choices to better fit AVR’s small register file and code-size constraints.
Risks: this is a heuristic; over-prioritizing instruction count may trade away latency or other secondary costs in some cases.
Study notes: compact but important for target-aware optimizer behavior.
