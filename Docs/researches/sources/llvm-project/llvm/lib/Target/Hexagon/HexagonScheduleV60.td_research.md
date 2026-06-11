# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV60.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV60.td`
Purpose: first full HVX-era schedule model, documenting scalar slot capabilities and CVI vector pipelines, then assembling scalar/HVX dependency and legacy itinerary fragments into `HexagonModelV60`. Important symbols are `HexagonV60ItinList`, `HexagonItinerariesV60`, and the large resource list including `CVI_XLSHF`, `CVI_MPY01`, `CVI_ALL`, `CVI_ALL_NOMEM`, and `CVI_ZW`.

Dependencies/integration: consumes `DepScalarItinV60`, `ScalarItin`, `DepHVXItinV60`, `HVXItin`, and `PseudoItin`. Study note: the extensive block comment is effectively architecture documentation for what later schedule models inherit structurally.
