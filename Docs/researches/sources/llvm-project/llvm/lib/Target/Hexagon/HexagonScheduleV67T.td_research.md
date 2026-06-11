# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV67T.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV67T.td`
Purpose: tiny-core V67 scheduling model with a narrower 3-issue machine and custom pseudo/load/store itineraries that only use `SLOT0`, `SLOT2`, and `SLOT3` meaningfully. Important symbols are `HexagonV67TPseudoItin`, `HexagonV67TItinList`, `HexagonItinerariesV67T`, `HexagonModelV67T`.

Dependencies/integration: combines `DepScalarItinV67T` with `DepHVXItinV67` and common HVX itineraries. Study note: unlike the full cores, this file materially changes issue width and slot availability, so it matters to packetization and scheduler heuristics.
