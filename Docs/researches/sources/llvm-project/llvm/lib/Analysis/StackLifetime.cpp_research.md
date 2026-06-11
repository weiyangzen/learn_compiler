# Research: sources/llvm-project/llvm/lib/Analysis/StackLifetime.cpp

Source group: `group-006260-6bfb08bc07c6`
Grouped report: `Docs/researches/groups/group-006260-6bfb08bc07c6_research.md`

## `sources/llvm-project/llvm/lib/Analysis/StackLifetime.cpp`
- Purpose: computes per-alloca liveness intervals from `llvm.lifetime.start/end` markers and CFG reachability.
- Important symbols: `StackLifetime::collectMarkers`, `calculateLocalLiveness`, `calculateLiveIntervals`, `isAliveAfter`, `getLiveRange`, printer support via `LifetimeAnnotationWriter`, and `StackLifetimePrinterPass`.
- Dependencies/configuration: uses DFS over reachable basic blocks, instruction numbering, `BitVector`-based block facts, and `IntrinsicInst::isLifetimeStartOrEnd`.
- Integration role: foundational analysis for stack-oriented passes; it can answer whether an alloca is alive after a given instruction and print IR annotated with alive allocas.
- Risks: only reachable blocks are modeled; allocas without start markers are treated as fully live; same-block marker ordering is critical and reconstructed explicitly. The fixed-point liveness solver is whole-graph iterative, not worklist-driven.
- Study notes: there are two liveness modes, `May` and `Must`; `Must` is implemented via “may be dead” propagation then bit-flipped at the end.
