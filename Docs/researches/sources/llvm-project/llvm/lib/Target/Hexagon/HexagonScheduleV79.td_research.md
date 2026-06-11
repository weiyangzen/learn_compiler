# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV79.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV79.td`
Purpose: V79 schedule assembly. Important symbols are `HexagonV79ItinList`, `HexagonItinerariesV79`, `HexagonModelV79`.

Dependencies/integration: uses `DepScalarItinV79` and `DepHVXItinV79` on the standard Hexagon/HVX unit set. Study note: no explicit resource comment block here, so readers need `HexagonSchedule.td` and included dep files for detail.
