# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineLoopUtils.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineLoopUtils.h`
- Purpose: declares a targeted CFG transform for peeling a single-block machine loop.
- Important symbols: `LoopPeelDirection` chooses front vs back peel; `PeelSingleBlockLoop` clones the loop block, rewrites PHIs, and inserts an unconditional branch.
- Dependencies: `MachineBasicBlock`, `MachineRegisterInfo`, `TargetInstrInfo`.
- Integration role: small utility used by loop transforms that need one-iteration duplication after instruction selection.
- Risks: preconditions are strict: exactly one self-successor and one self-predecessor among two successors/predessors; trip count is explicitly not updated, so surrounding analyses or metadata may become stale if callers assume otherwise.
- Study notes: useful to pair with `MachineLoopInfo` and PHI handling in `MachineSSAUpdater`.
