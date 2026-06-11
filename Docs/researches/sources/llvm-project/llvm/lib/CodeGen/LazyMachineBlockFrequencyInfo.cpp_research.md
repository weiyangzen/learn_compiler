# Research: sources/llvm-project/llvm/lib/CodeGen/LazyMachineBlockFrequencyInfo.cpp

Source group: `group-006283-949bdcf704a7`
Grouped report: `Docs/researches/groups/group-006283-949bdcf704a7_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LazyMachineBlockFrequencyInfo.cpp`
- Purpose: provides a lazy alternative to `MachineBlockFrequencyInfo`, only computing MBFI when a client actually asks for it.
- Important symbols: `calculateIfNotAvailable()` first reuses an existing `MachineBlockFrequencyInfoWrapperPass` if present, else constructs missing dependencies on demand (`MachineDominatorTree`, `MachineLoopInfo`) and computes `OwnedMBFI`; `releaseMemory()` clears cached owned analyses.
- Dependencies: requires `MachineBranchProbabilityInfo`; optionally consumes or synthesizes `MachineLoopInfo` and `MachineDominatorTree`.
- Integration role: analysis pass for clients that may not always need machine block frequencies, reducing unnecessary compile-time cost in pipelines where MBFI is rarely queried.
- Risks: on-demand construction means hidden analysis cost can appear at first query site; preservation assumptions matter because cached owned analyses are local to the pass instance and reset in `releaseMemory()`.
- Study notes: `runOnMachineFunction()` merely captures `MF`; all real work is deferred. This file is mostly lifecycle/analysis plumbing rather than algorithmic MBFI computation.
