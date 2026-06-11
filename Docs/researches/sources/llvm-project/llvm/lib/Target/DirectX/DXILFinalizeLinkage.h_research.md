# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILFinalizeLinkage.h

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILFinalizeLinkage.h`
- Purpose: declarations for new and legacy linkage-finalization passes.
- Important symbols: `DXILFinalizeLinkage` and `DXILFinalizeLinkageLegacy`.
- Integration role: pipeline-visible API for the linkage cleanup stage.
- Risks/study notes: comment documents intended policy clearly: only shader entry points and exported functions remain program-visible.
