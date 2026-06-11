# Research: sources/llvm-project/llvm/lib/CodeGen/MachineLoopInfo.cpp

Source group: `group-006291-0e17ddb93ea9`
Grouped report: `Docs/researches/groups/group-006291-0e17ddb93ea9_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineLoopInfo.cpp`
- Purpose: machine-level loop analysis wrapper plus `MachineLoop` utilities. It instantiates generic loop analysis for `MachineBasicBlock` and exposes loop-structure, preheader, metadata, and invariance helpers used by machine passes.
- Important symbols/configuration: `MachineLoopAnalysis`, `MachineLoopInfoWrapperPass`, `MachineLoopInfo::calculate/invalidate`; `MachineLoop::getTopBlock`, `getBottomBlock`, `findLoopControlBlock`, `getStartLoc`, `getLoopID`, `isLoopInvariantImplicitPhysReg`, `isLoopInvariant`; `MachineLoopInfo::findLoopPreheader`.
- Dependencies: built on `MachineDominatorTree` and generic `LoopInfoBase`; invariance queries depend on `MachineRegisterInfo`, `TargetRegisterInfo`, and `TargetInstrInfo`.
- Integration role: foundational analysis for passes like `MachineLICM`. It translates CFG dominance into machine-loop structure and exposes machine-aware invariance rules, especially around physical registers and live-ins.
- Risks: loop invariance at machine level is stricter than IR-level intuition because physical registers, dead defs, and allocatable ambient registers matter; speculative preheader discovery is heuristic and may reject multi-loop-sharing candidates.
- Study notes: `isLoopInvariant` is the most useful routine here. It explains why machine LICM cannot treat physical-register uses/defs naively and why live-in/clobber state matters.
