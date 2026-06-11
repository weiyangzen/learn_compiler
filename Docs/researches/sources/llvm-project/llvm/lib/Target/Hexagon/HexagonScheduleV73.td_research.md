# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV73.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV73.td`
Purpose: V73 schedule assembly. Important symbols are `HexagonV73ItinList`, `HexagonItinerariesV73`, `HexagonModelV73`.

Dependencies/integration: uses `DepScalarItinV73` and `DepHVXItinV73` plus common legacy/pseudo itinerary fragments. Study note: only composition is visible here; comments indicate some lingering old scalar/HVX itineraries are still required.
