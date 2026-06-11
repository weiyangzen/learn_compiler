# Research: sources/llvm-project/llvm/lib/CodeGen/MachineBlockFrequencyInfo.cpp

Source group: `group-006288-fe4c3932567e`
Grouped report: `Docs/researches/groups/group-006288-fe4c3932567e_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineBlockFrequencyInfo.cpp`
- Purpose: implements machine-level block frequency analysis, printers, graph visualization hooks, and legacy/new-PM wrappers. `MachineBlockFrequencyInfo` is a thin owner around an internal `ImplType`.
- Important symbols/config: debug/visualization flags include `view-machine-block-freq-propagation-dags`, `view-block-layout-with-bfi`, `print-machine-bfi`, plus externally defined function-name and hotness filters. `MachineBlockFrequencyAnalysis::run` uses `MachineBranchProbabilityAnalysis` and `MachineLoopAnalysis`.
- Dependencies/integration: depends on machine CFG structure, branch probabilities, and loop info. The DOT/GraphTraits specializations let LLVM graph viewers render machine CFGs with frequency and layout-order annotations. `onEdgeSplit` updates a new successor’s frequency from predecessor frequency times edge probability.
- Risks/study notes: invalidation is CFG-sensitive; preserved CFG analyses keep results alive. Because visualization and printing are controlled by global flags, this file doubles as debugging infrastructure used by other passes such as the MIR sample-profile loader. `getBlockProfileCount` and `getProfileCountFromFreq` only work when underlying profile context exists, hence the `std::optional` interface.
