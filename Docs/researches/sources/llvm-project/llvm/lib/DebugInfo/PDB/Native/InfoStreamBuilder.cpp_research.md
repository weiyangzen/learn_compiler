# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/InfoStreamBuilder.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/InfoStreamBuilder.cpp`
- Writes the logical inverse of `InfoStream`: sizes stream `StreamPDB` in `finalizeMsfLayout()` and serializes `InfoStreamHeader`, named streams, a zero terminator, and feature enums in `commit()`.
- Important state is `Ver`, `Age`, `Signature`, `Guid`, `Features`, and `HashPDBContentsToGUID`; integration is via `MSFBuilder`/`WritableMappedBlockStream`. Risk: header fields for build identity are intentionally zeroed here and must be patched later by `PDBFileBuilder::commit()`.
