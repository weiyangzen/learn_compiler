# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLiveVariables.cpp

Source group: `group-006512-cedc9f51e66c`
Grouped report: `Docs/researches/groups/group-006512-cedc9f51e66c_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonLiveVariables.cpp`
Purpose: Hexagon-specific machine-function pass for recomputing physical-register liveness, updating non-entry live-ins, kill/dead flags, and maintaining auxiliary use/def and block-distance data for later Hexagon passes.

Important symbols/configuration:
- `HexagonLiveVariables` is the pass wrapper; `HexagonLiveVariablesImpl` owns the actual data and algorithms.
- Core state:
  - `PhysRegDef` / `PhysRegUse`: per-block last-def/last-use tracking.
  - `MBBUseDefs`: block-level `(Uses-before-defs, Defs-before-uses)`.
  - `MIUseDefs`: instruction-level bitvectors of uses/defs.
  - `MBBLiveOuts`: live-out sets per block.
  - `DistanceMap`: approximate block size in instruction bytes via `QII->getSize`.
- Requires `MachineDominatorTree` and `MachinePostDominatorTree`, though the visible implementation does not directly use them in the shown logic.
- `gatherBlocksDF` computes a depth-first traversal order for iterative liveness propagation.

Dependencies:
- Uses `HexagonInstrInfo` for instruction properties and size, `TargetRegisterInfo` for alias/subreg/superreg walking, and `MachineRegisterInfo` for allocatable/live-in handling.
- Built on LLVM machine CFG and bitvector infrastructure.

Integration role:
- Rebuilds physical-register liveness after Hexagon-specific transformations that generic liveness may not model well, especially with predication, bundles, and packetization.
- `updateLocalLiveness` also reconstructs bundles after temporarily unbundling to refresh kill flags, preserving a `memShufDisabled` bundle bit through `HexagonInstrInfo`.
- Incremental hooks (`incrementalUpdate`, `addNewMBB`, `addNewMI`) support backend passes that move or add instructions/blocks.

Risks:
- Comments explicitly call out incomplete predication handling: predicated defs are mostly treated as “not defs” for some analyses, which is conservative but semantically lossy.
- Physical-register liveness uses dense `BitVector`s sized to all regs and linear scans over reg masks; correctness is favored over efficiency.
- `constructUseDef` resets `MBBLiveOuts` for a block; comments note this can make incremental workflows fragile.
- `incrementalUpdate` is documented as “extremely fragile” and assumes successor usage properties that are not generally guaranteed.
- Bundle rebuilding in `updateLocalLiveness` depends on correct unbundle/rebundle sequencing and on `HexagonInstrInfo::getBundleNoShuf`/`setBundleNoShuf`.

Study notes:
- The pass is about physical register liveness, not SSA virtual-register dataflow.
- Read in order: `constructUseDef` -> `handlePhysRegUse/Def` -> `updateGlobalLiveness` -> `updateLocalLiveness`.
- The code shows how Hexagon compensates for backend features that make generic kill/dead maintenance unreliable, especially bundled instructions and predication.
