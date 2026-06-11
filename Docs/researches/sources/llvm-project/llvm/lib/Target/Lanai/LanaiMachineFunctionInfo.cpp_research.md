# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiMachineFunctionInfo.cpp

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiMachineFunctionInfo.cpp`
Purpose: out-of-line vtable anchor and cloning support for per-function Lanai state. Important symbols: `anchor`, `clone`. Dependencies/integration: used by `LanaiTargetMachine::createMachineFunctionInfo` and cloning infrastructure. Risks/study notes: logic is intentionally tiny; correctness depends on the header state remaining trivially cloneable.
