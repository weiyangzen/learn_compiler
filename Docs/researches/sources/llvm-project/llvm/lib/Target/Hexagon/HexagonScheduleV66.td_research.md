# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV66.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV66.td`
Purpose: V66 schedule assembly, structurally identical to V65 but binding to V66 dependency itineraries. Important symbols are `HexagonV66ItinList`, `HexagonItinerariesV66`, `HexagonModelV66`.

Dependencies/integration: uses `DepScalarItinV66` and `DepHVXItinV66` with common legacy itinerary fragments. Study note: this is another thin version-wrapper over shared schedule machinery.
