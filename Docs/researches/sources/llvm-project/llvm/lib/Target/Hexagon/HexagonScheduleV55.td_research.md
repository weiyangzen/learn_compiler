# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV55.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonScheduleV55.td`
Purpose: V55 scheduling update over V5, still itinerary-based but with explicit per-itinerary latency arrays for pseudo/load/store forms and endloop. Important symbols mirror V5: `HexagonV55PseudoItin`, `HexagonV55ItinList`, `HexagonItinerariesV55`, `HexagonModelV55`.

Dependencies/integration: composes `DepScalarItinV55`; retains 4-wide issue and incomplete model status. Study note: compared with V5, the visible change is richer latency annotation rather than a new unit topology.
