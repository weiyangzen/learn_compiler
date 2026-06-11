# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV75.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV75.td`
Purpose: V75 schedule assembly with the same top-level model shape as recent full cores. Important symbols are `HexagonV75ItinList`, `HexagonItinerariesV75`, `HexagonModelV75`.

Dependencies/integration: binds `DepScalarItinV75` and `DepHVXItinV75`. Study note: another architecture tag file; any real V75 behavior changes must be in the included dep-itinerary sources, not here.
