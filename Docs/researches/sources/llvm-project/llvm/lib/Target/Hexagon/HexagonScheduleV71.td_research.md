# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV71.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV71.td`
Purpose: V71 full-core schedule assembly. Important symbols are `HexagonV71ItinList`, `HexagonItinerariesV71`, and `HexagonModelV71`.

Dependencies/integration: binds `DepScalarItinV71` and `DepHVXItinV71` into the common resource model. Study note: functionally another version-selector file; architecture-specific cost behavior lives in the dependency itinerary includes.
