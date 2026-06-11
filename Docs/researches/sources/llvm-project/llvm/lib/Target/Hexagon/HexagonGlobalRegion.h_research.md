# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGlobalRegion.h

Source group: `group-006507-b908386f7cf7`
Grouped report: `Docs/researches/groups/group-006507-b908386f7cf7_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGlobalRegion.h`
- Purpose: declarations for the lightweight region/liveness infrastructure used by Hexagon global scheduling code.
- Important symbols:
  - `LivenessInfo` encapsulates per-block `LiveIns`/`LiveOuts` plus operand parsing and incremental liveness update helpers.
  - `BasicBlockRegion` models a sequence of `MachineBasicBlock*` with stable ordering, per-block `LivenessInfo`, and lookup/removal helpers.
- Dependencies: LLVM `BitVector`, `DenseMap`, `TargetInstrInfo`, `TargetRegisterInfo`, `TargetMachine`, plus STL containers and smart pointers.
- Integration role: gives higher-level region code a place to attach block ordering and liveness state without modifying `MachineBasicBlock` directly.
- Risks:
  - Interface exposes mutation helpers (`addBBtoRegion`, `RemoveBBFromRegion`) but no explicit consistency pass beyond local index updates.
  - `findMBB`/`findNextMBB` are region-membership/order utilities only; there is no CFG validation in the interface.
- Study notes: pair this header with the `.cpp` to see which parts are real dataflow logic versus simple region container mechanics.
