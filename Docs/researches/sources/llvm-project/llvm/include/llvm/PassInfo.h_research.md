# Research: sources/llvm-project/llvm/include/llvm/PassInfo.h

Source group: `group-006226-e05f9e594f56`
Grouped report: `Docs/researches/groups/group-006226-e05f9e594f56_research.md`

## `sources/llvm-project/llvm/include/llvm/PassInfo.h`
Purpose: stores registry metadata for a pass class. Important symbols: `PassInfo` fields for friendly name, command-line argument, pass ID, CFG-only and analysis flags, default-constructor callback, and `createPass()`. Dependencies: only `StringRef` and forward-declared `Pass`. Integration role: `PassRegistry`, `RegisterPass`, and dynamic pass lookup/create APIs all flow through `PassInfo`. Risks/study notes: command-line pass creation only works when `NormalCtor` exists; `PassID` equality is pointer identity, so stable static IDs are fundamental.
