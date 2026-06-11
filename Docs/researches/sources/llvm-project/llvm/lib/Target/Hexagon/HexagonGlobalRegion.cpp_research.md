# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGlobalRegion.cpp

Source group: `group-006507-b908386f7cf7`
Grouped report: `Docs/researches/groups/group-006507-b908386f7cf7_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonGlobalRegion.cpp`
- Purpose: partial infrastructure for Hexagon global scheduling regions, mainly per-block liveness bookkeeping for regions of machine basic blocks.
- `LivenessInfo`:
  - Constructor initializes `LiveIns` from block live-ins and `LiveOuts` from successor live-ins.
  - `parseOperands` computes per-instruction/bundle def/use/kill, treating predicated defs conservatively via `isPredicatedDef`.
  - `UpdateLiveness` recomputes live-ins by scanning a block backward from successor-driven live-outs.
- `BasicBlockRegion`:
  - Holds an ordered list of region blocks plus a `LivenessInfo` object per block.
  - `addBBtoRegion` appends blocks and seeds new liveness state.
- Dependencies: `HexagonGlobalRegion.h`, `HexagonTargetMachine.h`, `HexagonInstrInfo`, LLVM machine CFG APIs, `BitVector`, and debug support.
- Integration role: support code for global/VLIW scheduling experiments rather than a full scheduler itself; the file comment explicitly describes it as incomplete infrastructure.
- Risks:
  - Assumes acyclic regions with side exits and no side entrances.
  - Live-outs are approximated only from successor live-ins.
  - `UpdateLiveness` updates block live-ins but does not show broader fixed-point propagation across the whole region.
  - TODO notes acknowledge missing alias filtering and incomplete predicate handling.
- Study notes: this file is best read as scaffolding. The meaningful logic is in `parseOperands` and `UpdateLiveness`; region formation and scheduling policy are not implemented here.
