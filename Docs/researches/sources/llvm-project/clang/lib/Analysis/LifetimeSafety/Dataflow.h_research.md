# Research: sources/llvm-project/clang/lib/Analysis/LifetimeSafety/Dataflow.h

Source group: `group-004847-b17de20714d4`
Grouped report: `Docs/researches/groups/group-004847-b17de20714d4_research.md`

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/Dataflow.h`
- Purpose: lightweight CRTP dataflow driver used by lifetime-safety analyses instead of the newer flow-sensitive framework.
- Important symbols: `Direction`, `ProgramPoint`, and template `DataflowAnalysis<Derived,LatticeType,Dir>`; it stores per-block in/out states and per-fact point states, runs forward/backward worklists, and dispatches fact-specific `transfer()` overloads by `Fact::Kind`.
- Dependencies/integration/risk/study notes: integrates `CFG`, `AnalysisDeclContext`, `FactManager`, and `DataflowWorklist`; joins happen at block entry and transfer is fact-sequential within blocks; risks are simplicity-driven limitations called out in comments (“maybe use the dataflow framework”), especially around convergence behavior and lack of richer environment modeling.
