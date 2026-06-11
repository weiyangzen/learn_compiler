# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiSelectionDAGInfo.cpp

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiSelectionDAGInfo.cpp`
Purpose: target-specific SelectionDAG utility hooks, currently only a stub memcpy hook. Important symbols: constructor wiring `LanaiGenSDNodeInfo`, `EmitTargetCodeForMemcpy`. Dependencies/integration: exposed via subtarget as `SelectionDAGTargetInfo`. Risks/study notes: `EmitTargetCodeForMemcpy` effectively declines custom lowering even for constant sizes, so generic expansion or libcall handling remains in force.
