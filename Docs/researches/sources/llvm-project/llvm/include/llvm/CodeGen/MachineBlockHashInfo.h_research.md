# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineBlockHashInfo.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineBlockHashInfo.h`
- Purpose: computes hash summaries for machine basic blocks, including composite “blended” hashes intended for matching/inference scenarios.
- Important symbols: `BlendedBlockHash` with `Offset`, `OpcodeHash`, `InstrHash`, `NeighborHash`, `combine`, `distance`; result/analysis/printer/legacy pass wrappers expose `getMBBHash`.
- Dependencies/integration: keyed by `MachineBasicBlock*`; likely used by profile matching or similarity-based tooling.
- Risks/study notes: distance computation asserts equal `OpcodeHash`, so matching pipeline must prefilter by opcode signature; comments emphasize neighbor context over raw offset.
