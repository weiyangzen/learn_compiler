# Research: sources/llvm-project/llvm/include/llvm/Support/DXILABI.h

Source group: `group-006232-e67690ded611`
Grouped report: `Docs/researches/groups/group-006232-e67690ded611_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/DXILABI.h`
- Purpose: stable DXIL ABI constants/enums that must match the external DXIL format.
- Important symbols: `ResourceClass`, `ResourceDimension`, `ResourceKind`, `ElementType`, `ExtPropTags`, `SamplerType`, `SamplerFeedbackType`, `MinWaveSize`, `MaxWaveSize`, `getResourceClassName`.
- Dependencies: `StringRef`, `<cstdint>`.
- Integration role: shared vocabulary for DXIL IR/metadata/object handling where numeric stability matters.
- Risks/study notes: enum values are ABI-sensitive by design; reordering or renumbering would be a format break. `ResourceKind::NumEntries` suggests code may size tables from it, so it is more than documentation.
