# Research: sources/llvm-project/llvm/lib/CodeGen/PHIElimination.cpp

Source group: `group-006297-f6d05d29e448`
Grouped report: `Docs/researches/groups/group-006297-f6d05d29e448_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/PHIElimination.cpp`
Purpose: lowers machine PHI nodes out of SSA form by inserting copies or `IMPLICIT_DEF`s on predecessor edges, while preserving/update live analyses and optionally splitting critical edges to improve coalescing.

Important symbols/configuration: command-line flags `disable-phi-elim-edge-splitting`, `phi-elim-split-all-critical-edges`, and `no-phi-elim-live-out-early-exit` alter splitting policy; `PHIEliminationImpl::run` orchestrates edge splitting, `leaveSSA()`, PHI-use analysis, lowering, and cleanup; `LowerPHINode` is the core transformer; `VRegPHIUseCount`, `ImpDefs`, and `LoweredPHIs` track edge-local usage counts, deferred dead implicit defs, and reusable lowered PHIs.

Dependencies: tightly integrated with `MachineRegisterInfo`, `LiveVariables`, `LiveIntervals`, `MachineLoopInfo`, dominator/postdominator trees, branch probability/frequency info, and helper `findPHICopyInsertPoint` from `PHIEliminationUtils`. It also uses target hooks `createPHIDestinationCopy`, `createPHISourceCopy`, and `isUnspillableTerminator`.

Integration role: this is the canonical SSA-destruction pass before some register allocators. It also opportunistically splits critical edges when doing so can reduce copy interference or keep copies out of loops.

Risks: correctness depends on synchronizing multiple analyses during mutation. `LowerPHINode` has many special cases: all-undef PHIs, reused incoming registers for identical PHIs, unspillable terminators, kill/dead flag transfer, and direct live-interval surgery. The pass explicitly distinguishes `LiveVariables` and `LiveIntervals` semantics for PHI uses on edges.

Study notes: the best reading path is `run()` -> `SplitPHIEdges()` -> `analyzePHINodes()` -> `LowerPHINode()`. The reusable-PHI optimization (`LoweredPHIs`) only activates when all predecessors are critical, to avoid hashing cost and because identical lowered PHIs otherwise do not usefully recur.
