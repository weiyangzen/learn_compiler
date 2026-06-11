# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/GsymCreatorV1.h

Source group: `group-006186-24594d81ed08`
Grouped report: `Docs/researches/groups/group-006186-24594d81ed08_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/GSYM/GsymCreatorV1.h`
Defines the V1 concrete emitter by specializing `GsymCreator`. Only version-specific pieces are `calculateHeaderAndTableSize`, `createNew`, `getStringOffsetSize` via `Header`, and `encode`. Dependencies are just the base creator and `Header`, and the integration role is classic contiguous-layout GSYM emission. Study note: this header is thin by design; the real version split is between V1 fixed-layout headers/tables and V2 global-section layout.
