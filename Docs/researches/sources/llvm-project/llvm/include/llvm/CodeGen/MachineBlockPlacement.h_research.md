# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineBlockPlacement.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineBlockPlacement.h`
- Purpose: declarations for machine block placement and placement-stats passes in the new PM.
- Important symbols/configuration: `MachineBlockPlacementPass(bool AllowTailMerge)`, `run`, `printPipeline`, and `MachineBlockPlacementStatsPass`.
- Dependencies/integration: participates in backend layout optimization pipeline; `AllowTailMerge` is the only surfaced knob here.
- Risks/study notes: behavioral detail is absent in the header, so profitability and CFG-mutation policy live entirely in implementation.
