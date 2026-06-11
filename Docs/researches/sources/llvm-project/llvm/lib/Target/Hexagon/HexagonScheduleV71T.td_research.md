# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV71T.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV71T.td`
Purpose: V71 tiny-core schedule model, analogous to V67T with 3-wide issue and custom pseudo/load/store timing. Important symbols are `HexagonV71TPseudoItin`, `HexagonV71TItinList`, `HexagonItinerariesV71T`, `HexagonModelV71T`.

Dependencies/integration: combines `DepScalarItinV71T`, `DepHVXItinV71`, and shared HVX itineraries. Study note: tiny-core models are the main place in this subset where issue width differs from 4, so they matter for subtarget-specific scheduling behavior.
