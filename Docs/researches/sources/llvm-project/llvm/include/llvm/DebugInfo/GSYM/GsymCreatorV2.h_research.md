# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/GsymCreatorV2.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/GsymCreatorV2.h`
Defines the V2 concrete emitter with GlobalData-based layout. Like V1, it overrides `calculateHeaderAndTableSize`, `createNew`, `getStringOffsetSize` via `HeaderV2`, and `encode`. Dependencies are `GsymCreator` and `HeaderV2`; integration role is selecting 64-bit string/info offsets and the more flexible section table model. Study note: the main behavioral difference from V1 is file layout, not the higher-level creator workflow.
