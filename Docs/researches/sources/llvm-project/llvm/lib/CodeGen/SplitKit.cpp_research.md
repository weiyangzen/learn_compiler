# Research: sources/llvm-project/llvm/lib/CodeGen/SplitKit.cpp

Source group: `group-006312-6fb76c0ee65c`
Grouped report: `Docs/researches/groups/group-006312-6fb76c0ee65c_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SplitKit.cpp`
Purpose: implements live-range split analysis and mutation utilities used by register allocation.

Important symbols/config:
- `InsertPointAnalysis`: caches per-block last legal split point, especially around EH pads and `INLINEASM_BR`.
- `SplitAnalysis::analyzeUses` / `calcLiveBlockInfo`: classify where a live interval is used, live-through, or has gaps; computes `UseBlocks`, `ThroughBlocks`, loop-IV heuristic.
- `SplitEditor`: performs edits via `LiveRangeEdit`, mapping parent values to new intervals, inserting copies/remats, and rewriting uses.
- Key editing primitives: `openIntv`, `enterIntv*`, `leaveIntv*`, `useIntv`, `overlapIntv`, `finish`.
- Value mapping machinery: `defValue`, `forceRecompute`, `transferValues`, `rewriteAssigned`, `extendPHIKillRanges`.
- Spill/complement policies: `SM_Partition`, `SM_Size`, `SM_Speed`; `hoistCopies` changes complement behavior materially.

Dependencies/integration:
- Tight coupling with `LiveIntervals`, `VirtRegMap`, `MachineDominatorTree`, `MachineLoopInfo`, `MachineBlockFrequencyInfo`, target copy/remat hooks, and subrange lane-mask logic.
- Used as a utility layer rather than a standalone pass.

Risks:
- Correctness depends on exact slot-index placement and PHI/live-in reconstruction; many routines assume same-block or same-parent-value invariants.
- Subregister/subrange handling is complex; partial-copy/remat bugs would silently corrupt liveness.
- Complement interval overlap modes trade simpler partitioning for fewer copies but more recomputation/hoisting complexity.

Study notes:
- Read in order: `SplitAnalysis` -> `SplitEditor` primitive operations -> `finish`.
- `defFromParent` is the central “materialize this value here” routine, deciding between rematerialization, copy, or `IMPLICIT_DEF`.
- The file mixes analysis and mutation; keep mental separation between “where could we split?” and “how do we rewrite intervals and code?”
