# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV65.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV65.td`
Purpose: V65 schedule assembly for scalar/HVX/pseudo itineraries. Important symbols are `HexagonV65ItinList`, `HexagonItinerariesV65`, and `HexagonModelV65` with unchanged 4-wide issue and load latency 1.

Dependencies/integration: composed from `DepScalarItinV65`, `ScalarItin`, `DepHVXItinV65`, `HVXItin`, and `PseudoItin`. Study note: the file is mostly a version binding layer; real timing/resource detail is elsewhere.
