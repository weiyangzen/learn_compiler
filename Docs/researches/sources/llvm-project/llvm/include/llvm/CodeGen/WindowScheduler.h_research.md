# Research: sources/llvm-project/llvm/include/llvm/CodeGen/WindowScheduler.h

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/WindowScheduler.h`
Purpose: declares the target-independent “window scheduling” software pipelining framework for loops, described here as a stage-count-2 modulo-style scheduler using a triplicated basic block. Important symbols/configuration: `WindowSchedulingFlag` (`WS_Off`, `WS_On`, `WS_Force`), `WindowScheduler` state for original/triple MBBs and DAGs, maps from cloned to original MIs, cycle/order tracking, and overridable steps like `initialize`, `generateTripleMBB`, `analyseII`, `schedulePhi`, `expand`, and `updateLiveIntervals`. Dependencies include machine scheduling infrastructure, loop info, register info, and `TargetSubtargetInfo`. Integration role: optional loop scheduler for targets with severe resource conflicts, usable before or after RA via derivation. Risks/study notes: the algorithm is elaborate and clone-heavy, so correctness depends on faithfully restoring MBB/DAG state and mapping cycles back to originals; the comments note multi-trip dependency limits and target-specific derivation needs.
