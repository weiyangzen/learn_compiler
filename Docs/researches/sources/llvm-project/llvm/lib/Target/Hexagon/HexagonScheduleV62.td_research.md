# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV62.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV62.td`
Purpose: V62 itinerary assembly, mostly a composition file rather than a new resource definition file. Important symbols are `HexagonV62ItinList`, `HexagonItinerariesV62`, and `HexagonModelV62`.

Dependencies/integration: combines `DepScalarItinV62`, `ScalarItin`, `DepHVXItinV62`, `HVXItin`, and `PseudoItin` against the same V60-era resource set. Study note: comments indicate `ScalarItin` persists only for a small set of legacy instructions.
