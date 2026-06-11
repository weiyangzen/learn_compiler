# Research: sources/llvm-project/clang/lib/Analysis/LifetimeSafety/LiveOrigins.cpp

Source group: `group-004847-b17de20714d4`
Grouped report: `Docs/researches/groups/group-004847-b17de20714d4_research.md`

## `sources/llvm-project/clang/lib/Analysis/LifetimeSafety/LiveOrigins.cpp`
- Purpose: backward dataflow computing which origins are live at each fact and why, including certainty (`Must` vs `Maybe`) and a causing fact pointer.
- Important symbols: local `Lattice` wraps `LivenessMap`; `AnalysisImpl` implements `join` plus transfers for `UseFact`, `OriginEscapesFact`, `IssueFact`, `OriginFlowFact`, `KillOriginFact`, and `ExpireFact`; `LiveOriginsAnalysis` is the pimpl wrapper.
- Dependencies/integration/risk/study notes: built on `Dataflow.h`, `FactManager`, and persistent map factories; its join deliberately demotes one-sided liveness to `Maybe` and chooses lexically earlier causing facts for determinism; correctness risk centers on this abstraction choice, since diagnostic dominance in `Checker.cpp` depends directly on the `Must/Maybe` distinction.
