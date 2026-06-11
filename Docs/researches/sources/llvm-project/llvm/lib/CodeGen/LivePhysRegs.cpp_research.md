# Research: sources/llvm-project/llvm/lib/CodeGen/LivePhysRegs.cpp

Source group: `group-006286-448d244b8d63`
Grouped report: `Docs/researches/groups/group-006286-448d244b8d63_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LivePhysRegs.cpp`
- Purpose: utility for tracking liveness of physical registers while walking machine instructions forward or backward.
- Important symbols/configuration: `removeDefs`, `addUses`, `stepBackward`, `stepForward`, `available`, `addBlockLiveIns`, `addBlockLiveOuts`, `addPristines`, `recomputeLivenessFlags`, `computeLiveIns`, `addLiveIns`, `isPhysRegUsedAfter`.
- Dependencies: uses `MachineInstrBundle` operand iteration, `MachineFrameInfo` callee-saved metadata, `MachineBasicBlock` livein/liveout lists, and `TargetRegisterInfo` aliasing/subregister knowledge.
- Integration role: lightweight alternative to full live-interval analysis for local/block-level reasoning, especially for recomputing physical kill/dead flags and deriving live-ins/live-outs around block boundaries.
- Risks: `stepForward` explicitly depends on accurate existing kill flags and is marked “not recommended”; correctness around dead defs, regmasks, and pristine/callee-saved treatment is target-sensitive.
- Study notes: compare `stepBackward` vs `stepForward`; backward stepping is the canonical model. `recomputeLivenessFlags` shows the intended end-to-end usage pattern.
