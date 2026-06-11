# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV68.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV68.td`
Purpose: V68 schedule assembly for the first qfloat-capable HVX generation in this subset, though the file itself only wires itinerary lists. Important symbols are `HexagonV68ItinList`, `HexagonItinerariesV68`, `HexagonModelV68`.

Dependencies/integration: uses `DepScalarItinV68`, `DepHVXItinV68`, plus shared legacy/pseudo itineraries and the common resource set. Study note: subtarget logic elsewhere keys qfloat enablement off v68+, so this schedule model is part of that generation boundary even without explicit qfloat mentions here.
