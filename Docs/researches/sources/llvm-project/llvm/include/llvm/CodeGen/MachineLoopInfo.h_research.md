# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineLoopInfo.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineLoopInfo.h`
- Purpose: defines machine-CFG natural loop analysis, loop objects, printer/wrapper passes, and graph traits.
- Important symbols: `MachineLoop` extends `LoopBase` with machine-specific helpers like `getTopBlock`, `getBottomBlock`, `findLoopControlBlock`, `getStartLoc`, `getLoopID`, and `isLoopInvariant`; `MachineLoopInfo` extends `LoopInfoBase` and adds `invalidate`, `findLoopPreheader`, and `calculate`; both new-PM (`MachineLoopAnalysis`, printer) and legacy (`MachineLoopInfoWrapperPass`) interfaces are exposed.
- Dependencies: `MachineBasicBlock`, `MachineFunctionPass`, pass manager, CFG/debug metadata, dominator tree, and `GenericLoopInfo`.
- Integration role: core loop analysis for machine LICM, pipelining, peeling, and region formation.
- Risks: loop invariance at MIR level is stricter than IR-level intuition because explicit physreg accesses and hidden side effects matter; `findLoopPreheader` has speculative and multi-loop-preheader modes that affect safety.
- Study notes: understand the distinction between structural loop queries inherited from `LoopBase` and MIR-specific legality/debug metadata helpers added here.
